# Research: sources/perfetto/src/ipc/virtual_destructors.cc

Source group: `group-007487-0b6f7b3d61aa`
Grouped report: `Docs/researches/groups/group-007487-0b6f7b3d61aa_research.md`

## `sources/perfetto/src/ipc/virtual_destructors.cc`
Purpose: provides out-of-line virtual destructor definitions for pure virtual IPC interfaces to satisfy `-Wweak-vtables`. It centralizes otherwise trivial one-line translation units.

Important symbols: destructors for `Client`, `Host`, `Service`, and `ServiceProxy::EventListener`. Integration role: linker/ABI support for interface types used across the IPC subsystem. Study note: this file is purely binary/ODR hygiene.
