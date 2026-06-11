# Research: sources/lttng-ust/tests/regression/abi0-conflict/ust_tests_hello.h

Source group: `group-007376-c307a187d43b`
Grouped report: `Docs/researches/groups/group-007376-c307a187d43b_research.md`

## `sources/lttng-ust/tests/regression/abi0-conflict/ust_tests_hello.h`
Purpose: API1 rich-payload provider schema reused by ABI-conflict regression apps. Important symbols: event `tptest` with broad field coverage and `tptest_sighandler`; deps: `<lttng/tracepoint.h>`. Integration role: gives UST-linked regression apps a real tracepoint payload while ABI interactions are exercised.
