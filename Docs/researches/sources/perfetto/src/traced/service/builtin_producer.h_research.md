# Research: sources/perfetto/src/traced/service/builtin_producer.h

Source group: `group-007552-f98d4561f41d`
Grouped report: `Docs/researches/groups/group-007552-f98d4561f41d_research.md`

## `sources/perfetto/src/traced/service/builtin_producer.h`
- Purpose: declares the built-in producer implementation and its internal state machines.
- Important symbols: nested `MetatraceState`, `LazyAndroidDaemonState`, `AndroidSdkSyspropGuardState`; testing seam `virtual bool SetAndroidProperty(...)`; `ConnectInProcess`.
- Dependencies: producer/service core interfaces, `TaskRunner`, `WeakPtrFactory`, `MetatraceWriter`.
- Integration role: state holder for traced-resident producer-side control features.
- Risks: lifetime-sensitive delayed tasks rely on `weak_factory_` being last member; state structs encode subtle semantics like monotonic `generation`.
