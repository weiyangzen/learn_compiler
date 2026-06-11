# Research: sources/lttng-ust/tests/regression/abi0-conflict/app_noust.c

Source group: `group-007376-c307a187d43b`
Grouped report: `Docs/researches/groups/group-007376-c307a187d43b_research.md`

## `sources/lttng-ust/tests/regression/abi0-conflict/app_noust.c`
Purpose: app not linked to liblttng-ust, optionally calling ABI0/ABI1-linked helper libraries. Important symbols/config: `USE_LIBZERO`, `USE_LIBONE`; deps: `libzero.h`, `libone.h`. Integration role: baseline non-UST process for indirect dependency conflict cases; risk/study note: behavior depends entirely on link-time flags chosen in the Makefile.
