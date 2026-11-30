# Moltaro.Signals

Remote wake-up signals for .NET: an embeddable in-memory host and a TCP client. A signal
carries no data; it says "look now", and the woken side reads the facts from its own
storage. Twenty sets while a signal is pending are one, one set wakes one waiting member
of each group on a key, and a client knows within seconds whether the host is alive.

A pool of workers shares one group, so a set wakes one lane; a waiter in a group of its
own wakes on every set. A set from any process reaches the members in every process, the
host's and its clients'.

## Install

```bash
dotnet add package Moltaro.Signals
```

`Moltaro.Signals.Hosting` registers the host or a client in a .NET generic host and brings
`Moltaro.Signals` with it:

```bash
dotnet add package Moltaro.Signals.Hosting
```

## Use

The process that owns the background work runs the host and registers it first; every
other process registers a client of it. The address the host listens on, which the
clients connect to, and the shared token come from the configuration:

```csharp
builder.Services.AddSignalHost(options =>
{
    options.ListenEndPoint = listenEndPoint;
    options.Token = token;
});
```

```csharp
builder.Services.AddSignalClient(options =>
{
    options.HostEndPoint = hostEndPoint;
    options.Token = token;
});
```

Code in either process uses the same `ISignals`. A worker waits, then does one full pass
over its storage; a publisher sets the key after its writing transaction has committed:

```csharp
using ISignalSubscription lane = signals.Subscribe("jobs", "workers");

while (!stoppingToken.IsCancellationRequested)
{
    // Joined first and after every reconnect, Signaled otherwise.
    await lane.WaitAsync(until: null, stoppingToken);

    // Whatever the result: one full pass, claiming the work in storage.
}
```

```csharp
SignalSetResult result = await signals.SetAsync("jobs", cancellationToken);
```

`Applied` with `Groups` 0 means nobody listens; `Unavailable` means that the client has no
connection right now.

## Documentation

The [full documentation on GitHub](https://github.com/andrton/Moltaro.Signals/blob/main/README.md)
shows with pictures how a set reaches the members of a group, how signals go between the
host process and the client processes, and what happens when a connection drops. The
[concept](https://github.com/andrton/Moltaro.Signals/blob/main/docs/concept.md) states the
guarantees, and the [protocol](https://github.com/andrton/Moltaro.Signals/blob/main/docs/protocol.md)
the wire format.

## License

[Apache License 2.0](https://github.com/andrton/Moltaro.Signals/blob/main/LICENSE)
