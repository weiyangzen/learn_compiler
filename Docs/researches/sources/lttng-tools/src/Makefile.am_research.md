# Research: sources/lttng-tools/src/Makefile.am

Source group: `group-007313-2540db406ac8`
Grouped report: `Docs/researches/groups/group-007313-2540db406ac8_research.md`

## `sources/lttng-tools/src/Makefile.am`
Purpose: top-level source subtree fan-out. Symbols/config: `SUBDIRS = vendor common lib bin`. Depends on Automake recursion. Integration role: establishes build order for major code areas. Risks/study notes: simple but directory ordering can matter for generated headers/libs.
