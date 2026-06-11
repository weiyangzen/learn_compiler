# Research: sources/lttng-ust/tests/regression/abi0-conflict/app_ust_dlopen.c

Source group: `group-007376-c307a187d43b`
Grouped report: `Docs/researches/groups/group-007376-c307a187d43b_research.md`

## `sources/lttng-ust/tests/regression/abi0-conflict/app_ust_dlopen.c`
Purpose: UST-linked app that additionally dlopens fake ABI0/ABI1 libraries in different orders, then emits tracepoints. Important symbols: same `dlopen_*` helpers as non-UST variant plus tracepoint loop; deps: `dlopen`, provider header. Integration role: strongest visible regression case because both static ABI1 presence and dynamic load ordering are combined; risk/study note: this is the scenario most likely to expose constructor-time detection bugs.
