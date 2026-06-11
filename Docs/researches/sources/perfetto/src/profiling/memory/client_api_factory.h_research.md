# Research: sources/perfetto/src/profiling/memory/client_api_factory.h

Source group: `group-007489-8d9b0324b524`
Grouped report: `Docs/researches/groups/group-007489-8d9b0324b524_research.md`

## `sources/perfetto/src/profiling/memory/client_api_factory.h`
- Purpose: declares the platform/environment-specific factory seam used by `client_api.cc` to bootstrap a `Client`.
- Important symbols: `StartHeapprofdIfStatic()` and `ConstructClient(UnhookedAllocator<Client>)`.
- Dependencies: only `UnhookedAllocator` and forward declaration of `Client`.
- Integration role: allows the same public API layer to work against Android central daemon mode, standalone forked mode, benchmarks, and tests by linking a different factory implementation.
- Risks: this is a link-time contract; missing or wrong implementation changes runtime behavior without any compile-time type mismatch beyond signature.
- Study notes: the design keeps `client_api.cc` agnostic to daemon topology.
