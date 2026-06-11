# Research: sources/lttng-ust/tests/compile/api1/hello-many/Makefile.am

Source group: `group-007376-c307a187d43b`
Grouped report: `Docs/researches/groups/group-007376-c307a187d43b_research.md`

## `sources/lttng-ust/tests/compile/api1/hello-many/Makefile.am`
Purpose: build rules for API1 many-event provider in normal and compat-disabled modes. Important configuration: `hello-many` and `hello-many-compatapi1`, the latter with `-DLTTNG_UST_COMPAT_API_VERSION=1`; deps: `liblttng-ust.la`. Integration role: checks both default headers and strict API1 mode compile.
