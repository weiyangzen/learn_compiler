# Research: sources/perfetto/include/perfetto/public/abi/tracing_session_abi.h

Source group: `group-007464-dfcf7f7ed705`
Grouped report: `Docs/researches/groups/group-007464-dfcf7f7ed705_research.md`

## `sources/perfetto/include/perfetto/public/abi/tracing_session_abi.h`
- Purpose: C ABI for creating, controlling, flushing, reading, and destroying tracing sessions.
- Key symbols: opaque `PerfettoTracingSessionImpl`; create/setup/start/stop functions; async stop/flush/read callbacks; blocking and async variants.
- Dependencies/integration: higher-level public session wrappers would build on this ABI.
- Risks/study notes: read callback is chunked and may be called repeatedly with `has_more`; async callbacks run on internal threads; flush semantics are documented as visibility fences, not durability guarantees.
