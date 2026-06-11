# Research: sources/perfetto/src/trace_processor/core/dataframe/runtime_dataframe_builder.h

Source group: `group-007498-8d5fdbc15b96`
Grouped report: `Docs/researches/groups/group-007498-8d5fdbc15b96_research.md`

## `sources/perfetto/src/trace_processor/core/dataframe/runtime_dataframe_builder.h`
- Purpose: lightweight runtime-facing builder that ingests rows from a `ValueFetcher`-like source and forwards them to `AdhocDataframeBuilder`.
- Important symbols: `RuntimeDataframeBuilder`, `Options`, templated `AddRow`, `Build`, `BuildRaw`, and `status`.
- Dependencies: `AdhocDataframeBuilder`, `Dataframe`, `StringPool`, dataframe specs, status utilities.
- Integration role: adapter layer for row-by-row construction when schema is only known by column names and row fetcher behavior at runtime. It interns strings through the shared `StringPool` and maps fetcher types to builder pushes/nulls.
- Risks: only supports int64/double/string/null and fatals on `kBytes`; type consistency enforcement is delegated to `AdhocDataframeBuilder`, so a failed `AddRow` leaves the builder in error state and further use is invalid; field name `coulumn_count_` is misspelled but functionally harmless.
- Study notes: although the class comment describes type inference and optimization, this header’s visible implementation is mostly a thin wrapper; the real storage-type/nullability/sort-state decisions happen inside `AdhocDataframeBuilder::Build()`.
