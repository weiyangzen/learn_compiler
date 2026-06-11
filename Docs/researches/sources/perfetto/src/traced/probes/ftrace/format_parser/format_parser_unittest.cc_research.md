# Research: sources/perfetto/src/traced/probes/ftrace/format_parser/format_parser_unittest.cc

Source group: `group-007549-e130f45e1187`
Grouped report: `Docs/researches/groups/group-007549-e130f45e1187_research.md`

## `sources/perfetto/src/traced/probes/ftrace/format_parser/format_parser_unittest.cc`
Covers parser success, failure, fuzz-ish truncation robustness, and field-name extraction. The `HappyPath` and `OnlyCommonFields` cases validate splitting common vs non-common fields and handling `print fmt:` termination; negative tests cover missing name/ID/fields; `BasicFuzzing` erases substrings from a valid sample to exercise crash resistance. Dependencies are the parser header and gtest/gmock matchers. Integration role: these tests document the accepted tracefs text grammar and the intended minimal guarantees on malformed input. Risk note: the fuzz test only checks “does not crash,” not semantic correctness or stable error classification.
