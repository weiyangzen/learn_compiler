# Research: sources/lttng-ust/tests/compile/api0/ctf-types/ust_tests_ctf_types.h

Source group: `group-007376-c307a187d43b`
Grouped report: `Docs/researches/groups/group-007376-c307a187d43b_research.md`

## `sources/lttng-ust/tests/compile/api0/ctf-types/ust_tests_ctf_types.h`
Purpose: API0 tracepoint schema stressing enum metadata declarations and reuse. Important symbols: `TRACEPOINT_ENUM` for `testenum` and `testenum2`, events `tptest` and `tptest_bis` using `ctf_enum`; deps: `<lttng/tracepoint.h>`. Integration role: compile test for legacy enum metadata emission, duplicate enum references, range/value escaping, and type reusability; risk/study note: good file to compare directly with API1 `ust-fields` equivalents.
