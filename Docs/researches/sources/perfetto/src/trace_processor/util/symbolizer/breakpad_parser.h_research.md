# Research: sources/perfetto/src/trace_processor/util/symbolizer/breakpad_parser.h

Source group: `group-007542-40b377418b0a`
Grouped report: `Docs/researches/groups/group-007542-40b377418b0a_research.md`

## `sources/perfetto/src/trace_processor/util/symbolizer/breakpad_parser.h`
Purpose: declares the Breakpad parser and the parsed data model.

Important symbols/configuration: `Symbol`, `LineRecord`, and `RecordType { FUNC, PUBLIC }`. Public APIs expose parsing from file/string and address lookups. Test-only accessors expose raw symbol vectors.

Dependencies/integration: depends on `base::Status` and `base::StringView`; designed as a standalone parser reused by higher-level symbolizers.

Risks/study notes: ownership is simple but whole-file/in-memory. `file_path_` is immutable after construction. Comments document log-time lookup, but that only holds if `symbols_`, `public_symbols_`, and `line_records_` remain sorted by start address.
