# Research: sources/perfetto/src/trace_processor/util/sql_module_doc_parser.h

Source group: `group-007541-d8ea94f6f120`
Grouped report: `Docs/researches/groups/group-007541-d8ea94f6f120_research.md`

## `sources/perfetto/src/trace_processor/util/sql_module_doc_parser.h`
- Purpose: data model and API for extracting structured documentation from one stdlib SQL module file.
- Important symbols: `Column`, `Arg`, `TableOrView`, `Function`, `Macro`, `ParsedModule`, and `ParseStdlibModule`.
- Dependencies: only standard strings/vectors and fixed-width integer types are exposed.
- Integration role: schema for downstream doc tooling or module introspection layers; `exposed` flags let consumers filter internal (`_`-prefixed) objects without reparsing names.
- Risks: types are plain strings with no enum normalization, so downstream consumers must treat them as source-derived text; `ParseStdlibModule` requires input buffer stability only for the duration of the call, but the returned model is fully owning, so no lifetime hazard after return.
- Study notes: `Function::columns` is only meaningful for table functions, and `ParsedModule::errors` is explicitly non-fatal, so successful return does not imply clean parsing.
