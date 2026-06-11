# Research: sources/perfetto/python/generators/sql_processing/docs_parse.py

Source group: `group-007479-e00ce31cbe88`
Grouped report: `Docs/researches/groups/group-007479-e00ce31cbe88_research.md`

## `sources/perfetto/python/generators/sql_processing/docs_parse.py`
Purpose: parses extracted SQL docs into structured module/function/table metadata and enforces naming/documentation conventions.

Important symbols/configuration: `DocParseOptions`, `Arg`, parser classes (`TableViewDocParser`, `FunctionDocParser`, `TableFunctionDocParser`, `MacroDocParser`, `IncludeParser`), and output models (`ParsedModule`, `ModuleDoc`, `TableOrView`, `Function`, `TableFunction`, `Macro`, `Include`). `parse_file()` orchestrates module-doc extraction, object parsing, and error aggregation.

Dependencies/integration: depends on `DocsExtractor` plus many regex/constants from `sql_processing.utils`. Output is consumed by `stdlib_parser.py` and likely doc/lint generators.

Risks/study notes: validation is convention-heavy: module prefixes, snake_case, allowed SQL object types, per-column/arg documentation, return docs, and variadic argument ordering. Many checks are string/regex based, so malformed-but-close SQL can yield noisy parser errors rather than resilient recovery.
