# Research: sources/lttng-tools/tests/regression/ust/type-declarations/Makefile.am

Source group: `group-007347-db5c4f7119a6`
Grouped report: `Docs/researches/groups/group-007347-db5c4f7119a6_research.md`

## `sources/lttng-tools/tests/regression/ust/type-declarations/Makefile.am`
Purpose: builds the `type-declarations` test program and ships the Python validator. It adds `UST_CFLAGS`, `UST_LIBS`, `DL_LIBS`, and disables redundant-decls warnings for tracepoint headers.
Study notes: this is both build config and test packaging. Risk lies in keeping the program name/path aligned with `test_type_declarations.py`.
