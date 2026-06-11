# Research: sources/perfetto/include/perfetto/public/abi/backend_type.h

Source group: `group-007464-dfcf7f7ed705`
Grouped report: `Docs/researches/groups/group-007464-dfcf7f7ed705_research.md`

## `sources/perfetto/include/perfetto/public/abi/backend_type.h`
- Purpose: stable C enum-style flags for choosing producer backends.
- Key symbols: `PERFETTO_BACKEND_IN_PROCESS`, `PERFETTO_BACKEND_SYSTEM`, `typedef uint32_t PerfettoBackendTypes`.
- Dependencies/integration: consumed by higher-level producer init wrapper.
- Risks/study notes: simple bitmask ABI; future backends would need new flag values without breaking existing semantics.
