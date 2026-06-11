# Research: sources/perfetto/src/trace_processor/util/symbolizer/breakpad_parser_unittest.cc

Source group: `group-007542-40b377418b0a`
Grouped report: `Docs/researches/groups/group-007542-40b377418b0a_research.md`

## `sources/perfetto/src/trace_processor/util/symbolizer/breakpad_parser_unittest.cc`
Purpose: contract tests for Breakpad parsing and lookup behavior.

Important symbols/configuration: covers empty files, missing files, `FUNC`/`PUBLIC` parsing, optional `m` flag, names with spaces, module-header enforcement, address range lookup, `FILE`/LINE source-location mapping, and malformed record failures.

Dependencies/integration: uses `TempFile` for file-path parsing and direct `ParseFromString` for deterministic fixtures.

Risks/study notes: tests strongly imply first-line `MODULE` is mandatory and any parse failure should leave lookups unusable. There is no visible test for out-of-order breakpad records, duplicate file IDs, or non-ASCII symbol/file names.
