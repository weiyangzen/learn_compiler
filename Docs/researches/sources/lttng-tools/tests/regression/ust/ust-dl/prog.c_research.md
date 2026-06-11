# Research: sources/lttng-tools/tests/regression/ust/ust-dl/prog.c

Source group: `group-007347-db5c4f7119a6`
Grouped report: `Docs/researches/groups/group-007347-db5c4f7119a6_research.md`

## `sources/lttng-tools/tests/regression/ust/ust-dl/prog.c`
Purpose: dynamic-loader driver that mixes `dlopen`, optional `dlmopen`, repeated opens, symbol lookup, one `foo()` call, and balanced `dlclose()` calls. It is designed to trigger both user-space tracing hooks and library load/unload metadata events.
Study notes: key dependencies are `libfoo.so`, `libbar.so`, `libzzz.so`, `dlsym`, and `dlerror`; build config provides `_GNU_SOURCE` and `HAVE_DLMOPEN`. Risk: behavior is libc/platform dependent, especially around namespace loading and duplicate opens.
