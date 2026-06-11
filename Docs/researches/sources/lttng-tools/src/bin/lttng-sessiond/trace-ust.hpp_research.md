# Research: sources/lttng-tools/src/bin/lttng-sessiond/trace-ust.hpp

Source group: `group-007322-45801937d585`
Grouped report: `Docs/researches/groups/group-007322-45801937d585_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/trace-ust.hpp`
Feature-gated wrapper around the runtime UST version check. If `HAVE_LIBLTTNG_UST_CTL` is absent, the inline stub returns `true`, allowing non-UST builds to compile without extra conditionals. Integration role: compile-time portability shim.
