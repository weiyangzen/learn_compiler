# Research: sources/perfetto/src/trace_processor/core/dataframe/runtime_dataframe_builder_unittest.cc

Source group: `group-007499-ccaa24c4f4fe`
Grouped report: `Docs/researches/groups/group-007499-ccaa24c4f4fe_research.md`

## `sources/perfetto/src/trace_processor/core/dataframe/runtime_dataframe_builder_unittest.cc`
- Purpose: exercises `RuntimeDataframeBuilder` end-to-end, especially type inference, nullability, sort/duplicate-state derivation, `_auto_id` injection, integer downcasting, and error propagation through `Build()`.
- Important symbols: `DataframeBuilderTest::BuildDf` builds rows via `TestRowFetcher`; custom `PrintTo` and `operator==` make `ColumnSpec` assertions readable; `VerifyData` validates row materialization against expected storage/layout.
- Dependencies: pulls in dataframe runtime builder, `Dataframe`, `specs.h`, `StringPool`, test helpers, and gTest/gMock matchers like `ElementsAre`.
- Integration role: this is the visible contract for builder semantics. The tests show how consumers should expect columns to be typed (`Uint32`/`Int32`/`Int64`/`Double`/`String`/`Id`), when sortedness degrades to `Unsorted`, and how nullability flips to `SparseNull`.
- Risks: some expectations are intentionally asymmetric, e.g. string/double columns often keep `HasDuplicates` even for unique sorted samples, so downstream code must not assume duplicate-state precision across all types. Error tests also show builder can enter a terminal error state where subsequent `Build()` fails.
- Study notes: useful cases to read first are mixed int/double promotion, non-representable `int64_t` to `double`, all-null columns defaulting to nullable `Uint32`, and `Id`/`SetIdSorted` inference.
