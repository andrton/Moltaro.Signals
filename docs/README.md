# Documentation

Product documentation and active work are kept apart.

| Document or folder | What it holds | How it changes |
| --- | --- | --- |
| [`concept.md`](concept.md) | **The concept**: where the library comes from, its semantics, protocol principles, accepted decisions D1–D15, non-goals and quality bar. The authority for what the library guarantees | A guarantee or a decision changes only with the owner's approval, in the same change as the code that follows it |
| [`protocol.md`](protocol.md) | **The wire protocol**: the exact grammar, written with the sprint that introduces it | With every change of the protocol, together with its version |
| [`images/`](images) | **Pictures** that `README.md` and the explanations show | With the document that shows them |
| [`explanations/`](explanations/signal-delivery.md) | **Explanations** for a reader: the architecture and how the library works, each as Markdown and as a self-contained HTML page, animated in the main cases. Not a specification: the concept and `protocol.md` own the rules | As `AGENTS.md`, "Documentation", says |
| [`work/`](work/README.md) | **Working documents**: what is being built now. Epics, their goals, requirements and open questions | Often, while the work is in progress. A working document describes intent, not delivered behavior |

## Rules

- **A document lives next to the code it changes.** Documentation of this library and of
  the packages in this repository belongs here. The plan and rationale for using the
  library inside another product belong to that product's repository.
- **This repository is public.** Nothing specific to a private product goes into it. A
  requirement that comes from a particular consumer is written here in general terms: what
  a consumer needs, not how that consumer is built.
- **A decision is not an implementation.** A document states plainly what exists and what
  is only planned.
- **A picture has a light and a dark file.** `images/<name>-light.svg` and
  `images/<name>-dark.svg` draw the same picture, each on its own background. A document
  shows them with `<picture>`: its `<source media="(prefers-color-scheme: dark)">` names the
  dark file, and its `<img>` names the light file and carries an alt text that tells the
  whole story. The paths are relative, so a picture shows on a branch as on `main`. An
  explanation in HTML embeds both files as data URIs, so that the page opens on its own.
  Any animation only adds motion: the picture tells the whole story without it.
- **The package README is [`src/PackageReadme.md`](../src/PackageReadme.md), not
  `README.md`.** nuget.org gets no pictures, only the link: it renders a package README
  without HTML and drops relative images, so the file has neither. It says in a few
  sentences what the library is, how to install it and the smallest use, and links to the
  full documentation on GitHub; its links are absolute and point to `main`.

## Working documents

- [Current work and epics](work/README.md)
- [Development process](work/process.md): roles, sprints, review and severity of findings
- [Branches and releases](work/branches.md): where work is committed, what `main` refuses,
  how a version is released
- [Exceptions to the rules](work/exceptions.md): every place where the project departs from
  a rule of `AGENTS.md`, and why
- [Open questions](work/open-questions.md): what a sprint found and nothing answers yet
