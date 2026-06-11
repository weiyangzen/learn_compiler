# Research: sources/lttng-ust/tests/regression/abi0-conflict/app_ust.c

Source group: `group-007376-c307a187d43b`
Grouped report: `Docs/researches/groups/group-007376-c307a187d43b_research.md`

## `sources/lttng-ust/tests/regression/abi0-conflict/app_ust.c`
Purpose: UST-linked app that emits tracepoints and can also call ABI0/ABI1-linked helper libraries. Important symbols: `LTTNG_UST_TRACEPOINT_DEFINE`, `lttng_ust_tracepoint(ust_tests_hello, tptest, ...)`, optional `USE_LIBZERO/USE_LIBONE`; deps: provider header plus helper libs. Integration role: runtime conflict case where the process already has ABI1 loaded before indirect libraries participate; study note: same payload schema as other hello tests, but the focus is library coexistence.
