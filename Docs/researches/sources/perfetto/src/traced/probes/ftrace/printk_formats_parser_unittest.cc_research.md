# Research: sources/perfetto/src/traced/probes/ftrace/printk_formats_parser_unittest.cc

Source group: `group-007550-cc9e68ace9a1`
Grouped report: `Docs/researches/groups/group-007550-cc9e68ace9a1_research.md`

## `sources/perfetto/src/traced/probes/ftrace/printk_formats_parser_unittest.cc`
Purpose: validates zero-address dropping, duplicate-address tolerance, colon-containing names, large 64-bit address parsing, and robustness to malformed text. The tests show the parser accepts lightly malformed but salvageable forms like missing quotes or `0x3:"No gap"`.

Study notes: coverage confirms the parser is best-effort rather than strict; `AllZeros` explicitly establishes that address `0` is treated as unusable noise.
