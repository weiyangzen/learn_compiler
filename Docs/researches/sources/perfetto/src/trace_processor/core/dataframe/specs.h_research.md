# Research: sources/perfetto/src/trace_processor/core/dataframe/specs.h

Source group: `group-007499-ccaa24c4f4fe`
Grouped report: `Docs/researches/groups/group-007499-ccaa24c4f4fe_research.md`

## `sources/perfetto/src/trace_processor/core/dataframe/specs.h`
- Purpose: central type/specification layer for dataframe queries and schemas, covering filter/sort/distinct/limit specs plus runtime and compile-time dataframe column specs.
- Important symbols: `FilterSpec`, `DistinctSpec`, `SortSpec`, `LimitSpec`, `ColumnSpec`, `DataframeSpec`, `TypedColumnSpec`, `TypedDataframeSpec`, `CreateTypedDataframeSpec`, and `CreateTypedColumnSpec`.
- Dependencies: re-exports many core type tags from `common/*_types.h` and `ValueFetcher`, so callers can use `dataframe::Uint32`, `dataframe::Eq`, `dataframe::SparseNull`, etc. without qualifying `core::`.
- Integration role: `ColumnSpec` is the runtime schema currency used by tests and likely planning; `Typed*Spec` bridges compile-time metadata to runtime `DataframeSpec`, including mutator types derived from storage/nullability.
- Risks: `TypedDataframeSpec` requires at least one column via `static_assert`; `mutate_variant` is manually enumerated and must stay aligned with supported storage types; compile-time helpers assume `StorageType::VariantTypeAtIndex` mappings are stable.
- Study notes: the most useful subtlety is `TypedColumnSpec::mutate_type`, which becomes `std::optional<...>` for nullable columns and plain value type for `NonNull`.
