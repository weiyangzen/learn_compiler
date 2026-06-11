# Research: sources/lttng-ust/tests/compile/api0/ctf-types/Makefile.am

Source group: `group-007376-c307a187d43b`
Grouped report: `Docs/researches/groups/group-007376-c307a187d43b_research.md`

## `sources/lttng-ust/tests/compile/api0/ctf-types/Makefile.am`
Purpose: build rule for the API0 CTF enum/type compile sample. Important configuration: `ctf-types` program sources, link against `liblttng-ust.la`, `-Werror=old-style-definition`; deps: local header and tp TU. Integration role: compile-check for enum metadata macros under legacy API; risk/study note: strict warning-as-error catches header macro regressions.
