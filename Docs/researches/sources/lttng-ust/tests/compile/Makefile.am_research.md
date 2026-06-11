# Research: sources/lttng-ust/tests/compile/Makefile.am

Source group: `group-007376-c307a187d43b`
Grouped report: `Docs/researches/groups/group-007376-c307a187d43b_research.md`

## `sources/lttng-ust/tests/compile/Makefile.am`
Purpose: root compile-test dispatcher for API-compatibility suites. Important configuration: `SUBDIRS = api0 api1`. Integration role: separates legacy API0 and newer API1 compile coverage; risk/study note: build-only coverage, not runtime validation by itself.
