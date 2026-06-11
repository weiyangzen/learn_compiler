# Research: sources/perfetto/src/profiling/common/interning_output.h

Source group: `group-007488-f99ee87c6b49`
Grouped report: `Docs/researches/groups/group-007488-f99ee87c6b49_research.md`

## `sources/perfetto/src/profiling/common/interning_output.h`
- Purpose: declaration of the incremental interning emission helper.
- Important symbols: output methods, `IsCallstackNew`, `ClearHistory`, and `HeapprofdNextIndexMutable` for a separate monotonically increasing heap-profiler index.
- Dependencies/integration: sits between common interning structures and `TraceWriter`/pbzero encoding.
- Risks/study notes: comments note `next_index_` is orthogonal to the rest of incremental state, so blindly clearing all tracker state may be semantically wrong for heapprofd callers.
