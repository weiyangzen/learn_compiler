# Research: sources/perfetto/src/trace_processor/util/sql_module_doc_parser_unittest.cc

Source group: `group-007542-40b377418b0a`
Grouped report: `Docs/researches/groups/group-007542-40b377418b0a_research.md`

## `sources/perfetto/src/trace_processor/util/sql_module_doc_parser_unittest.cc`
Purpose: executable spec for `ParseStdlibModule`/`ParsedModule`; this is the only visible evidence for the SQL stdlib doc parser contract.

Important symbols/configuration: local `Parse(std::string_view)` helper bridges test strings into `ParseStdlibModule(sql.data(), uint32_t(sql.size()))`. Tests cover `table_views`, `functions`, `macros`, `errors`, `exposed`, argument/column descriptions, scalar vs table functions, delegating functions, multiline comments, license-header exclusion, and parse-error recording.

Dependencies/integration: depends on `sql_module_doc_parser.h` and `gtest/gmock`. The parser is expected to understand Perfetto SQL extensions like `CREATE PERFETTO TABLE/VIEW/FUNCTION/MACRO`, `RETURNS TABLE(...)`, `DELEGATES TO`, and `Expr`.

Risks/study notes: tests imply name-based exposure rules (`_internal_*` => `exposed == false`) and that only contiguous `--` comments immediately associated with declarations become descriptions. There is no visible coverage for malformed-but-partially-valid modules, duplicate names, unusual SQL quoting, or ordering guarantees beyond append order.
