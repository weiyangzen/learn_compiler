# Research: sources/lttng-ust/tests/regression/abi0-conflict/app_noust_dlopen.c

Source group: `group-007376-c307a187d43b`
Grouped report: `Docs/researches/groups/group-007376-c307a187d43b_research.md`

## `sources/lttng-ust/tests/regression/abi0-conflict/app_noust_dlopen.c`
Purpose: non-UST app that dlopens fake ABI0 and/or ABI1 libraries in specific orders. Important symbols: `struct lib_desc`, `dlopen_abi0`, `dlopen_abi1`, `dlopen_abi0_abi1`, `dlopen_abi1_abi0`, `dlopen_abi1_abi1`; deps: `dlopen`, CLI string parsing. Integration role: explicit load-order regression exerciser for UST ABI conflict detection without static linkage; risk/study note: it only checks `dlopen` success/failure, so the interesting logic lives in constructors and library-side detection.
