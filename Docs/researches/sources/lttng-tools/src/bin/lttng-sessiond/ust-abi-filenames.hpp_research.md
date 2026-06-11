# Research: sources/lttng-tools/src/bin/lttng-sessiond/ust-abi-filenames.hpp

Source group: `group-007322-45801937d585`
Grouped report: `Docs/researches/groups/group-007322-45801937d585_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-abi-filenames.hpp`
Declares ABI filename accessors with `HAVE_LIBLTTNG_UST_CTL` gating; non-UST builds return empty string views. Integration role: compile-time abstraction used by config path generation. Risk/study note: callers that build endpoints from these names must handle empty views or avoid the path entirely in no-UST builds.
