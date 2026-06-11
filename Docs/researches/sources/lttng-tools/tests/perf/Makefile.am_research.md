# Research: sources/lttng-tools/tests/perf/Makefile.am

Source group: `group-007344-a9d8c583f88d`
Grouped report: `Docs/researches/groups/group-007344-a9d8c583f88d_research.md`

## `sources/lttng-tools/tests/perf/Makefile.am`
- Build logic for performance-related tests.
- When `LTTNG_TOOLS_BUILD_WITH_LIBPFM` is enabled, it links `-lpfm`, registers `test_perf_raw`, and builds the helper binary `find_event` from `find_event.c`.
- TAP driver setup matches other test subtrees and includes `warn_processes.sh` as a post-script.
- Integration role is conditional PMU/perf validation; without libpfm this subtree effectively disappears.
