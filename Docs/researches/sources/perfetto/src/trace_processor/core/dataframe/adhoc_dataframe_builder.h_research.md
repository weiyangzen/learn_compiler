# Research: sources/perfetto/src/trace_processor/core/dataframe/adhoc_dataframe_builder.h

Source group: `group-007497-454a74bb0e92`
Grouped report: `Docs/researches/groups/group-007497-454a74bb0e92_research.md`

## `sources/perfetto/src/trace_processor/core/dataframe/adhoc_dataframe_builder.h`
- Public API and most inline logic for the adhoc dataframe builder.
- Important symbols: `NullabilityType`, `AdhocColumnType`, `AdhocDataframeBuilderOptions`, `AdhocDataframeBuilder`, `PushNonNull`, `PushNonNullUnchecked`, `PushNull`, `Build`, `BuildRaw`, `ReportTypeMismatch`, `CheckDuplicate`.
- Dependencies: dataframe/storage/spec types, `StringPool`, `BitVector`, `FlexVector`, Perfetto status/logging/compiler helpers.
- Integration role: main caller-facing construction API for building dataframes from ad hoc column appends.
- Risks/study notes: mixed int/double columns allow limited coercion in both directions, but only when integer values are exactly representable as doubles; error status is sticky and later returned by `Build`; `_auto_id` emission is opt-out.
