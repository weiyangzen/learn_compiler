# Research: sources/lttng-tools/tests/regression/ust/overlap/Makefile.am

Source group: `group-007347-db5c4f7119a6`
Grouped report: `Docs/researches/groups/group-007347-db5c4f7119a6_research.md`

## `sources/lttng-tools/tests/regression/ust/overlap/Makefile.am`
Purpose: top-level automake file for the `overlap` regression, with `SUBDIRS = demo` plus the top-level `test_overlap` script. It coordinates building the demo shared objects before the script runs.
Study notes: the split between `demo/` build artifacts and top-level script is the key integration point. Risk: `SUBDIRS` ordering matters because the script expects the demo artifacts to exist.
