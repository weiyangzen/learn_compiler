# Research: sources/lttng-ust/tests/regression/abi0-conflict/Makefile.am

Source group: `group-007376-c307a187d43b`
Grouped report: `Docs/researches/groups/group-007376-c307a187d43b_research.md`

## `sources/lttng-ust/tests/regression/abi0-conflict/Makefile.am`
Purpose: build matrix for ABI0/ABI1 coexistence regression tests. Important configuration: fake ABI0 shared lib `libfakeust0.la`, ABI1-linked `libone.la`, ABI0-linked `libzero.la`, many app variants linked/not linked to UST, dlopen variants, and script `test_abi0_conflict`; deps: `liblttng-ust.la`, libtool modules, local tracepoint header. Integration role: creates explicit process/linkage combinations to test detection of old ABI contamination and load-order behavior; study note: this file is the manifest for the whole regression scenario.
