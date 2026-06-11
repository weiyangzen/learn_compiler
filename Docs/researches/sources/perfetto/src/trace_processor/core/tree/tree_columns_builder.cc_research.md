# Research: sources/perfetto/src/trace_processor/core/tree/tree_columns_builder.cc

Source group: `group-007500-50c0b3b23435`
Grouped report: `Docs/researches/groups/group-007500-50c0b3b23435_research.md`

## `sources/perfetto/src/trace_processor/core/tree/tree_columns_builder.cc`
Purpose: converts runtime-built raw dataframe columns into `TreeColumns`. `FlexVectorToSlab` copies typed flex-vector storage into raw bytes; `ConvertRawColumn` supports only `Int64`, `Double`, and `String` raw storage, defaulting all-null columns to zero-filled `Int64`; `TreeColumnsBuilder::Build()` validates the first two columns as `id` and `parent_id`, builds an `id -> row` map, normalizes parent ids into row indices or `kNullParent`, and converts all columns into tree storage.

Dependencies: runtime/adhoc dataframe builders, `StringPool`, storage/tree types, `FlatHashMap`, `FlexVector`, `Slab`, status helpers, and logging. Integration role: this is the ingestion step that canonicalizes arbitrary row input into a tree-normalized layout suitable for `TreeTransformer`. Risks: duplicate ids silently overwrite earlier rows in `id_to_row`; only a narrow storage-type subset is accepted from raw columns; all-null columns becoming `Int64` is a convention downstream code must tolerate. Study notes: parent lookup failure is a hard status error, so trees must be closed over the provided id set.
