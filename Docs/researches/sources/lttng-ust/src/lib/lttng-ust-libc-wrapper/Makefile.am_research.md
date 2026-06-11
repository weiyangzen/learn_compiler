# Research: sources/lttng-ust/src/lib/lttng-ust-libc-wrapper/Makefile.am

Source group: `group-007373-665cd8ef9c65`
Grouped report: `Docs/researches/groups/group-007373-665cd8ef9c65_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-libc-wrapper/Makefile.am`
Automake rules for the malloc/calloc/free interposition wrapper library. Key integration is linkage against `liblttng-ust.la` and `$(DL_LIBS)` for `RTLD_NEXT` symbol resolution; study note: the wrapper tracks the main library soname for co-installability.
