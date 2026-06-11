# Research: sources/systemtap/remote.h

Source group: `group-007655-2b2b3ff72aff`
Grouped report: `Docs/researches/groups/group-007655-2b2b3ff72aff_research.md`

## `sources/systemtap/remote.h`
Defines the abstract `remote` interface with `prepare/start/finish`, optional poll hooks, factory `create`, and batch runners `run/run1/run2`. It depends on `session.h` and is the minimal execution contract used by `remote.cxx`; risk is mostly ownership/API sharpness because callers manage raw `remote*` and subclasses rely on virtual cleanup correctness.
