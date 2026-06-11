# Research: sources/perfetto/src/trace_processor/core/dataframe/adhoc_dataframe_builder.cc

Source group: `group-007497-454a74bb0e92`
Grouped report: `Docs/researches/groups/group-007497-454a74bb0e92_research.md`

## `sources/perfetto/src/trace_processor/core/dataframe/adhoc_dataframe_builder.cc`
- Implements a column-oriented dataframe builder that infers/validates types, tracks null overlays, computes sort/duplicate metadata, and emits optimized `Column` storage.
- Important symbols: constructor, `AddPlaceholderValue`, `BuildRaw`, `Build`, `CreateIntegerStorage`, `CreateNullStorageFromBitvector`, `GetIntegerSortStateFromProperties`, `GetSpecializedStorage`, `BuildSmallValueEq`, `EnsureNullOverlayExists`.
- Dependencies: `StringPool`, dataframe/spec/types APIs, `BitVector`, `FlexVector`, Perfetto status/logging helpers.
- Integration role: ingestion path for partially columnar data into the newer core dataframe abstraction.
- Risks/study notes: integer columns can be downcast or converted to implicit `Id` storage based on observed values; duplicate detection is heuristic and treats negative or very large values as duplicate-presence evidence; dense-null columns must synthesize placeholder values, which this file handles explicitly.
