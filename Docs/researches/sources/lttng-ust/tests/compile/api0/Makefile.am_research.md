# Research: sources/lttng-ust/tests/compile/api0/Makefile.am

Source group: `group-007376-c307a187d43b`
Grouped report: `Docs/researches/groups/group-007376-c307a187d43b_research.md`

## `sources/lttng-ust/tests/compile/api0/Makefile.am`
Purpose: groups API0 compile tests. Important configuration: subdirs `ctf-types`, `hello`, `hello-many`, `same_line_tracepoint`, optional `hello.cxx`; deps: `HAVE_CXX` gate. Integration role: ensures old macro spellings and metadata constructs still compile; risk/study note: scope is API surface compatibility, not semantic verification.
