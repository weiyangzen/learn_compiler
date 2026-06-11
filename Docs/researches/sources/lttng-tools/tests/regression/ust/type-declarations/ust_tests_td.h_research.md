# Research: sources/lttng-tools/tests/regression/ust/type-declarations/ust_tests_td.h

Source group: `group-007347-db5c4f7119a6`
Grouped report: `Docs/researches/groups/group-007347-db5c4f7119a6_research.md`

## `sources/lttng-tools/tests/regression/ust/type-declarations/ust_tests_td.h`
Purpose: provider `ust_tests_td` metadata definition for global enums and events using them. It covers repeated enum type reuse, multiple integral storage types, ranges, and `ctf_enum_auto` behavior.
Study notes: important symbols are `TRACEPOINT_ENUM(testenum/testenum2/testenum3)` and events `tptest`, `tptest_bis`, `test_auto`. Risk is metadata-centric: even small label/value edits will cascade into the validator’s expected textual mappings.
