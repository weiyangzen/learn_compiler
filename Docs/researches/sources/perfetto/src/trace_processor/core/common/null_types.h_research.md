# Research: sources/perfetto/src/trace_processor/core/common/null_types.h

Source group: `group-007497-454a74bb0e92`
Grouped report: `Docs/researches/groups/group-007497-454a74bb0e92_research.md`

## `sources/perfetto/src/trace_processor/core/common/null_types.h`
- Defines nullability/storage-layout tags for dataframe columns.
- Important symbols: `NonNull`, `SparseNull`, `SparseNullWithPopcountAlways`, `SparseNullWithPopcountUntilFinalization`, `DenseNull`, `Nullability`.
- Dependencies: `core::TypeSet`.
- Integration role: describes storage/access tradeoffs that higher-level dataframe code uses for specialization.
- Risks/study notes: the two sparse-popcount variants encode lifecycle/performance constraints that must be respected by consumers.
