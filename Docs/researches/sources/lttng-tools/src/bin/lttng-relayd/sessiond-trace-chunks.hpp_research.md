# Research: sources/lttng-tools/src/bin/lttng-relayd/sessiond-trace-chunks.hpp

Source group: `group-007315-4ad6eae31ee3`
Grouped report: `Docs/researches/groups/group-007315-4ad6eae31ee3_research.md`

## `sources/lttng-tools/src/bin/lttng-relayd/sessiond-trace-chunks.hpp`
- Purpose: public API for the relay’s per-sessiond trace chunk registry layer.
- Important symbols/config:
  - Opaque `sessiond_trace_chunk_registry`.
  - Exposes lifecycle and lookup/publish operations for chunks and anonymous chunks.
- Dependencies:
  - Thin declaration layer over `common/trace-chunk.hpp` and `common/uuid.hpp`.
- Integration role:
  - Used by session creation/teardown and trace chunk protocol handlers.
- Risks:
  - The interface does not encode ownership semantics; callers must know when returned chunks are referenced.
- Study notes:
  - Pair with the `.cpp` file; the interesting behavior is in lifetime/refcount policy, not the declarations.
