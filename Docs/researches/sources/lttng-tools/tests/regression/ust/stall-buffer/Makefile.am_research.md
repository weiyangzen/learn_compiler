# Research: sources/lttng-tools/tests/regression/ust/stall-buffer/Makefile.am

Source group: `group-007347-db5c4f7119a6`
Grouped report: `Docs/researches/groups/group-007347-db5c4f7119a6_research.md`

## `sources/lttng-tools/tests/regression/ust/stall-buffer/Makefile.am`
Purpose: ships the Python-based stall-buffer regression suite and helpers. It treats the Python files as scripts to be mirrored into OOT builds.
Study notes: the important configuration is the full helper/test list in both `noinst_SCRIPTS` and `EXTRA_DIST`. Any new helper omitted here would break OOT execution.
