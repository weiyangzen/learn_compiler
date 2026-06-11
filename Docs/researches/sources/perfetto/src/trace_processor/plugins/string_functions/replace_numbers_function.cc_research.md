# Research: sources/perfetto/src/trace_processor/plugins/string_functions/replace_numbers_function.cc

Source group: `group-007532-f976937e91cb`
Grouped report: `Docs/researches/groups/group-007532-f976937e91cb_research.md`

## `sources/perfetto/src/trace_processor/plugins/string_functions/replace_numbers_function.cc`
Purpose: implements `__intrinsic_strip_hex`, which normalizes numeric/hex-like substrings to `"<num>"`, and registers it through the plugin. Important symbols: `StripHexFunction::Step`, `StripHex`, `RegisterStripHexFunction`, `SqlStripHex`, and `StringFunctionsPlugin`. Dependencies include SQLite function helpers, `PerfettoSqlConnection`, and the sibling `StrSplit` registration path. Integration role: used as a low-level normalization helper for SQL/macros handling symbol-like strings with embedded addresses or numeric suffixes. Risks: logic is heuristic and ASCII/`isalnum`-based; it treats some sequences starting at string start or after non-alnum as replaceable, so false positives are possible; `std::string(input)` copies on every call. Study notes: `0x`/`0X` always forces replacement eligibility even if following chars are only `a-f`; negative threshold is rejected; null inputs propagate null.
