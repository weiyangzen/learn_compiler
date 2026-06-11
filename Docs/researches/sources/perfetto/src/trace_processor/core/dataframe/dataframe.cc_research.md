# Research: sources/perfetto/src/trace_processor/core/dataframe/dataframe.cc

Source group: `group-007498-8d5fdbc15b96`
Grouped report: `Docs/researches/groups/group-007498-8d5fdbc15b96_research.md`

## `sources/perfetto/src/trace_processor/core/dataframe/dataframe.cc`
- Purpose: implements dataframe construction, lifecycle, index management, row selection, plan wrapping, and memory-finalization behavior.
- Important symbols: `GatherInPlace`/`GatherBitsInPlace` support in-place row compaction; `PlanQuery` delegates to `QueryPlanBuilder`; `BuildIndex` uses `TypedCursor` over sorted output to derive a permutation; `Finalize` shrinks storage/null vectors; `HorizontalConcat` merges finalized tables while rebuilding `_auto_id`; `SelectRows` destructively filters a finalized dataframe by sorted unique indices.
- Dependencies: `StringPool`, `QueryPlanBuilder`, `TypedCursor`, `BitVector`, status utilities, and storage/nullability types.
- Integration role: central owner of columns/indexes and the source of query-planning inputs. It also maintains mutation counters so external cursor/cache users can detect invalidation.
- Risks: `SelectRows` requires sorted duplicate-free indices and mutates moved-from dataframe state in place; `Finalize` may reallocate storage, so stale external pointers become unsafe; `HorizontalConcat` trusts both inputs share compatible string-pool semantics and row counts; `Clear`/`Finalize` rely on exhaustive storage/nullability switches and `PERFETTO_FATAL` on unknown variants.
- Study notes: nullable sparse columns with `SparseNullWithPopcountAlways` rebuild prefix popcounts after row selection, while `SparseNullWithPopcountUntilFinalization` expects the prefix cache to be empty post-selection.
