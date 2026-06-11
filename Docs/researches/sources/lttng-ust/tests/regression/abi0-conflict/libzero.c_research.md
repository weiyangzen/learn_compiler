# Research: sources/lttng-ust/tests/regression/abi0-conflict/libzero.c

Source group: `group-007376-c307a187d43b`
Grouped report: `Docs/researches/groups/group-007376-c307a187d43b_research.md`

## `sources/lttng-ust/tests/regression/abi0-conflict/libzero.c`
Purpose: helper library explicitly linked against fake ABI0. Important symbols: `libzero_dummy()` calling `ltt_probe_register`, `libzero()` printing a message; deps: local fake ABI0 header. Integration role: indirect ABI0 dependency injector for conflict scenarios; study note: like `libone_dummy`, the dummy symbol is what matters for linkage.
