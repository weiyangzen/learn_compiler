# Research: sources/perfetto/src/profiling/memory/client_api_noop.cc

Source group: `group-007489-8d9b0324b524`
Grouped report: `Docs/researches/groups/group-007489-8d9b0324b524_research.md`

## `sources/perfetto/src/profiling/memory/client_api_noop.cc`
- Purpose: provides a stubbed-out implementation of the public heap profiling API that always disables profiling.
- Important symbols: all exported `AHeapProfile_*` functions return null/zero/false or no-op.
- Dependencies: only the public/internal API declarations.
- Integration role: link target for builds where heapprofd support is intentionally absent but ABI compatibility is still required.
- Risks: silent no-op behavior can mask misconfiguration if callers assume profiling is active.
- Study notes: useful as the baseline ABI surface; behavior is intentionally minimal and deterministic.
