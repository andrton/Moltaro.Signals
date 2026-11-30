# Moltaro.Signals

Remote wake-up signals for .NET. An embeddable in-memory host and a TCP client: `Set` is
idempotent per key, one waiter per group on a key wakes, and liveness is visible at once.
Made for the case where a message broker is used only as a wake-up doorbell.

## Status

Version 0.1.0, the first release. Both packages work as their documentation says:

- `SignalHost` is `ISignals` inside its own process, with every rule of signal delivery,
  deadlines, cancellation and the metrics below. After `Start` it listens over TCP and
  speaks version 1 of the [protocol](https://github.com/andrton/Moltaro.Signals/blob/main/docs/protocol.md).
- `SignalClient` is `ISignals` in other processes, with heartbeats, dead-peer detection,
  reconnection with backoff and `Joined` after every reconnect.
- `Moltaro.Signals.Hosting` registers either in a .NET generic host and writes the log
  lines below.

Versions stay 0.x until a first production adopter runs on the library.

## What it is, and what it is not

Background workers usually keep their work in a database and only need a nudge: "something
new is there, look now". This library gives that nudge as a signal that is either pending
or taken, not as a message:

- twenty sets while a signal is pending are one set;
- one set wakes exactly one waiting member of a group on a key, and every group gets its
  own: a pool of workers shares one group, and a waiter in a group of its own wakes on
  every set;
- a set from any process reaches the members in every process, the host's and its
  clients';
- a set that arrives while a member is working is waiting for it when it comes back;
- a member that dies mid-work hands the signal on;
- after a reconnect every member does one full pass, so the host can restart freely;
- a client knows within seconds whether the host is alive, and a set never waits for a
  connection.

It is not a message broker, a queue, a lock or a pub/sub bus with payloads. Signals carry
no data, have no history and are not persisted. See the
[concept](https://github.com/andrton/Moltaro.Signals/blob/main/docs/concept.md#9-non-goals-and-possible-later-work)
for the full list of non-goals.

## How delivery works

Each picture shows one rule; the
[explanations](https://github.com/andrton/Moltaro.Signals/blob/main/docs/explanations/signal-delivery.md)
go through them step by step.

### One member of a group, or every waiter

A group says who competes for a key. The members of one group on a key share each signal:
a set wakes one of those that wait. Every group on the key gets a signal of its own.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/groups-dark.svg">
  <img alt="One member of a group, or every waiter. Left, a pool of workers: three lanes subscribe to the key jobs in the group workers; one set of jobs wakes one lane, and the other two keep waiting. Right, long polls: three polls subscribe to the key inbox.7, each in a group of its own; every group gets its own signal, so one set of inbox.7 wakes all three polls." src="docs/images/groups-light.svg">
</picture>

So a pool of workers subscribes in one group: one set wakes one lane, and the lanes do not
race for the same rows. A waiter that has to wake on every set subscribes in a group of its
own. For example, a web application that holds long polls on several nodes gives each poll
a fresh group name; one set of the key then wakes every poll that waits on it, on every
node.

```csharp
// A lane of a worker pool: one group for all lanes, so one set wakes one lane.
using ISignalSubscription lane = signals.Subscribe("jobs", "workers");

// A long poll: a group of its own, so one set wakes every poll that waits on the key.
using ISignalSubscription poll = signals.Subscribe("inbox.7", Guid.NewGuid().ToString("N"));
```

The first wait of each poll returns `Joined` once the host has opened it, so the poll looks
in storage once before it waits for a signal. Every open subscription of a client counts
against the host's `MaxSubscriptionsPerConnection`, 1000 by default, which bounds the polls
one client holds at a time; the wait of a subscription beyond it reports
`InvalidOperationException`.

### Any process sets, any process waits

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/processes-dark.svg">
  <img alt="Any process sets, any process waits. One worker process runs the host, SignalHost, which keeps every signal in its memory; two web nodes each have a SignalClient with one TCP connection to it. One: web node 1 stores a job and sets jobs; its client sends SET 2 jobs, and the host wakes a lane of the worker in the group workers. Two: the worker stores a reply and sets inbox.7 in its own process, with no socket; the host sends SIG 1 on each connection, and the poll on every web node wakes, each poll in a group of its own." src="docs/images/processes-light.svg">
</picture>

The usual layout: the host runs in the one process that owns the background work, the
worker, and every web node that scales out is a client of it. Signals go both ways. A web
node stores a job and sets `jobs`; its client sends the set to the host, which wakes a lane
of the worker. The worker stores a reply and sets `inbox.7` on its host directly, with no
socket; the host sends the signal over each client connection, and every poll wakes. A set
from a web node reaches the polls on that same node in the same way.

### Pending, busy, handed on

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/coalescing-dark.svg">
  <img alt="A set while the member is busy waits for it. One member of the group workers on the key jobs waits; a set wakes it, and it is busy with one pass. Twenty sets come during the pass: the first leaves one signal pending, the other nineteen find it pending and do nothing. The next wait takes the pending signal and returns at once; one more pass reads all twenty changes from storage." src="docs/images/coalescing-light.svg">
</picture>

A signal is pending or taken; it never piles up. A member is busy from the signal it
receives until its next wait. A set during its pass leaves a signal pending, more sets
change nothing, and the next wait returns at once: one more pass covers them all.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/hand-on-dark.svg">
  <img alt="A busy member that is lost hands its signal on. A in client process 1 and B in client process 2 are members of the group workers on the key jobs. A set wakes A, and process 1 dies during A's pass. The host ends its connection at once when it closes, or after 3 seconds of silence; A was busy, so the host hands its signal on to B, which waits, and B does the pass." src="docs/images/hand-on-light.svg">
</picture>

A busy member that disposes its subscription, or whose connection is lost, hands its signal
on to its group on its key: a waiting member receives it, otherwise it becomes pending. The
host ends a closed connection at once and a silent one after `DeadPeerTimeout`, 3 seconds
by default.

### When the connection drops

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/reconnect-dark.svg">
  <img alt="The host restarts: Unavailable, then Joined. The host restarts and loses its memory; the client is Disconnected and retries. Meanwhile order 17 is stored, and the publisher's SetAsync answers Unavailable at once. The host listens again, empty, and the client connects. Once the host has opened the waiting member again, its wait returns Joined, and its full pass finds order 17." src="docs/images/reconnect-light.svg">
</picture>

A client that has no connection answers a set with `Unavailable` at once: it never waits
for a connection and never sends the set later. The host keeps its signals only in memory
and may restart at any time. After every reconnect, the first wait of each member returns
`Joined` once the host has opened it again, and the member does one full pass, which finds
the work whose set was `Unavailable`.

### Two rules of use

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/rules-of-use-dark.svg">
  <img alt="Set after the commit, and read the facts from storage. One: a publisher writes order 17 to storage and commits. Two: only then it sets the key. Three: the host gives a member a signal, which carries no data. Four: the member reads the facts from storage and claims order 17 there." src="docs/images/rules-of-use-light.svg">
</picture>

- **Set after the writing transaction has committed**, never inside it. A set inside it can
  wake a member that looks before the commit, finds nothing and waits again.
- **The woken side reads its own storage.** A signal carries no data and does not say how
  many changes came. Whatever its wait returns, the member does one full pass and claims
  the work in storage.

## Use

The process that owns the background work runs the host and registers it first, so that
its port is bound before its workers start:

```csharp
builder.Services.AddSignalHost(options =>
{
    options.ListenEndPoint = new IPEndPoint(IPAddress.Loopback, 0);
    options.Token = "sample-token";
});
builder.Services.AddSingleton<JobStore>();
builder.Services.AddHostedService<JobWorker>();
```

A process elsewhere registers a client of that host instead:

```csharp
builder.Services.AddSignalClient(options =>
{
    // The sample runs the host in this process; a real client names the host's address from its configuration.
    options.HostEndPoint = signalHost.LocalEndPoint;
    options.Token = "sample-token";
});
```

A worker's code is the same with either: it waits, then does one full pass over its own
storage.

```csharp
internal sealed class JobWorker(ISignals signals, JobStore store, IHostApplicationLifetime lifetime) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        using ISignalSubscription lane = signals.Subscribe("jobs", "workers");

        while (!stoppingToken.IsCancellationRequested)
        {
            SignalWaitResultEnum result = await lane.WaitAsync(until: null, stoppingToken);

            // Every result is followed by one full pass over the storage.
            while (store.TryClaim(out string? job))
            {
                Console.WriteLine($"The worker ({result}) processes {job}.");
                // Only so that the sample ends; a real worker keeps its loop running.
                lifetime.StopApplication();
            }
        }
    }
}
```

A publisher sets the key after its writing transaction has committed; `Applied` with
`Groups` 0 means nobody listens, `Unavailable` that the client has no connection right now:

```csharp
SignalSetResult result = await app.Services.GetRequiredService<ISignals>().SetAsync("jobs", cancellationToken);
```

A host in a process of its own runs this method until Ctrl+C:

```csharp
public static async Task RunAsync(IPEndPoint listenEndPoint, CancellationToken cancellationToken)
{
    using var stop = CancellationTokenSource.CreateLinkedTokenSource(cancellationToken);

    // Ctrl+C ends the wait below instead of the process, so that the host is disposed and closes its connections.
    using var ctrlC = PosixSignalRegistration.Create(PosixSignal.SIGINT, signal =>
    {
        signal.Cancel = true;
        stop.Cancel();
    });

    await using var host = new SignalHost(new SignalHostOptions
    {
        // An address of the internal network serves other machines; the loopback address only this one.
        ListenEndPoint = listenEndPoint,

        // Shared with every client. A real host reads it from its configuration, never from its code.
        Token = "sample-token",
    });

    host.Start();
    Console.WriteLine($"The host listens on {host.LocalEndPoint}.");

    // The cancellation is the expected end, not a failure.
    await Task.Delay(Timeout.Infinite, stop.Token).ConfigureAwait(ConfigureAwaitOptions.SuppressThrowing);

    Console.WriteLine("The host stops.");
}
```

All of this is taken from the
[samples](https://github.com/andrton/Moltaro.Signals/tree/main/src/Moltaro.Signals.Samples),
which run to the end with `dotnet run`.

## Metrics

Each `SignalHost` creates its own `Meter` named `Moltaro.Signals` (`SignalHost.MeterName`),
with the host as its scope. The instruments carry no tags.

| Instrument | Kind | Unit | Counts |
| --- | --- | --- | --- |
| `moltaro.signals.connections` | `UpDownCounter<long>` | `{connection}` | Client connections whose `HELLO` was accepted and that are open; a connection leaves it when its socket is closed |
| `moltaro.signals.subscriptions` | `UpDownCounter<long>` | `{subscription}` | Subscriptions open on the host, in-process and remote |
| `moltaro.signals.sets` | `Counter<long>` | `{set}` | Sets the host applied, in-process and remote |
| `moltaro.signals.coalesced` | `Counter<long>` | `{signal}` | Once per (key, group), ancestors included: a set that found a signal already pending. A signal handed on is not counted here |
| `moltaro.signals.deliveries` | `Counter<long>` | `{signal}` | Signals handed to a member: by a set or a signal handed on to a waiting member, or a pending signal taken by a wait. `Joined` is not counted |
| `moltaro.signals.handed_on` | `Counter<long>` | `{signal}` | Signals handed on because a busy member left while its group on that key kept at least one member: to a waiting member, or as a pending signal. A busy member that was the last of its group on that key hands nothing on and is not counted |

## Log lines

`Moltaro.Signals` itself writes no log. The hosting package writes these lines through the
container's `ILoggerFactory`; the named values are structured properties, and the message
text is not part of the contract.

| Category | Level | When | Values |
| --- | --- | --- | --- |
| `Moltaro.Signals.SignalHost` | Information | The host listens | `LocalEndPoint` |
| `Moltaro.Signals.SignalClient` | Information | Connected to the host | `HostEndPoint` |
| `Moltaro.Signals.SignalClient` | Warning | The connection to the host ended, or the host refused an attempt; then `Reason` begins with its code | `HostEndPoint`, `Reason` |

## Measured

Measured with the [measurement program](https://github.com/andrton/Moltaro.Signals/tree/main/src/Moltaro.Signals.Measurements)
on an Intel Core i9-13900H laptop (20 logical processors), Windows 10.0.26300, .NET 10.0.15,
Release build. Rates and latencies on this machine vary between runs by up to a factor of
five, and the maxima more; allocations do not, and retained memory by a few bytes.

| Scenario | Figure | Target |
| --- | --- | --- |
| In-process set to wake | p50 1.4 µs, p99 4.3 µs, maximum 180 µs | p50 under 50 µs |
| Sets per second on one thread, most of them coalesced | 10.4 million | At least 100,000 |
| Memory retained per (key, group) / per subscription | 190 / 142 bytes, flat over a million sets | Grows with keys × groups and subscriptions only |
| Loopback set to wake, from one client to a member on another | p50 125 µs, p99 422 µs, maximum 17.7 ms | p99 under 1 ms |
| Allocated per in-process wake / per set over loopback | 96 / 0.7 bytes | Reported |
| Sets per second from one client with 64 concurrent callers | 259,000 | Reported |

## Documentation

- [Concept](https://github.com/andrton/Moltaro.Signals/blob/main/docs/concept.md): where it
  comes from, semantics, protocol principles, decisions and quality bar.
- [Protocol](https://github.com/andrton/Moltaro.Signals/blob/main/docs/protocol.md): the wire,
  version 1, with a session you can type into `nc`.
- Explanations, each also as an animated or illustrated page to open from a checkout:
  [how a set wakes one member of each group on a key](https://github.com/andrton/Moltaro.Signals/blob/main/docs/explanations/signal-delivery.md),
  [why nothing is lost when a connection drops or the host restarts](https://github.com/andrton/Moltaro.Signals/blob/main/docs/explanations/connection-loss.md),
  and [how the library is built](https://github.com/andrton/Moltaro.Signals/blob/main/docs/explanations/architecture.md).
- [Documentation index](https://github.com/andrton/Moltaro.Signals/blob/main/docs/README.md).
- [How the project is built](https://github.com/andrton/Moltaro.Signals/blob/main/AGENTS.md):
  architectural principles, code style and working rules, for people and coding agents.

## Building

Requires the [.NET 10 SDK](https://dotnet.microsoft.com/download). Run the commands
from the `src` directory.

```bash
dotnet build
```

```bash
dotnet test
```

## Package

The packages are on nuget.org from version 0.1.0:
[Moltaro.Signals](https://www.nuget.org/packages/Moltaro.Signals), which depends on nothing
outside .NET, and [Moltaro.Signals.Hosting](https://www.nuget.org/packages/Moltaro.Signals.Hosting),
which registers the host or a client in a .NET generic host and brings `Moltaro.Signals`
with it.

```bash
dotnet add package Moltaro.Signals
```

```bash
dotnet add package Moltaro.Signals.Hosting
```

They are published by the
[Publish](https://github.com/andrton/Moltaro.Signals/blob/main/.github/workflows/publish.yml)
workflow when a version tag is pushed;
[branches and releases](https://github.com/andrton/Moltaro.Signals/blob/main/docs/work/branches.md)
describes how a version is released.

## License

[Apache License 2.0](https://github.com/andrton/Moltaro.Signals/blob/main/LICENSE)
