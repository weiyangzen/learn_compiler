# Research: sources/perfetto/src/trace_processor/plugins/string_functions/replace_numbers_function_unittest.cc

Source group: `group-007532-f976937e91cb`
Grouped report: `Docs/researches/groups/group-007532-f976937e91cb_research.md`

## `sources/perfetto/src/trace_processor/plugins/string_functions/replace_numbers_function_unittest.cc`
Purpose: unit tests for `SqlStripHex` semantics. Important coverage areas: `0x` prefixes, start-of-string matches, space-delimited digits, threshold handling, pure alpha no-op, mixed metadata strings, and dimension-like `100x100`. Integration role: documents intended normalization behavior more precisely than comments. Risks: tests bypass SQLite argument validation, so SQL-layer type/null behavior is uncovered. Study note: no adversarial tests for Unicode, punctuation edge cases, or negative thresholds.
