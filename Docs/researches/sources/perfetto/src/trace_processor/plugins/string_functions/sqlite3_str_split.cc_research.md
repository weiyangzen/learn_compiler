# Research: sources/perfetto/src/trace_processor/plugins/string_functions/sqlite3_str_split.cc

Source group: `group-007532-f976937e91cb`
Grouped report: `Docs/researches/groups/group-007532-f976937e91cb_research.md`

## `sources/perfetto/src/trace_processor/plugins/string_functions/sqlite3_str_split.cc`
Purpose: implements SQL scalar `str_split(str, delimiter, field)` by substring search. Important symbols are `StrSplit::Step` and the two static error strings. Dependencies are raw SQLite C API plus Perfetto result/error wrappers. Integration role: lightweight string token extraction utility for SQL queries/macros. Risks: text-only implementation, returns NULL for non-text input string rather than error, and repeatedly uses `strstr`/`strlen`; no UTF-8/grapheme awareness. Study notes: empty delimiter and negative/out-of-range field are handled explicitly; consecutive delimiters yield empty fields as expected.
