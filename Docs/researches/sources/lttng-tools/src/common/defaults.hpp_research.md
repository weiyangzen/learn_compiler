# Research: sources/lttng-tools/src/common/defaults.hpp

Source group: `group-007331-0fbf11b10e4a`
Grouped report: `Docs/researches/groups/group-007331-0fbf11b10e4a_research.md`

## `sources/lttng-tools/src/common/defaults.hpp`
- Purpose: central configuration header for default paths, environment variable names, socket locations, channel/timer sizes, networking defaults, and a few runtime helper declarations.
- Important symbols: many `DEFAULT_*` macros covering sessiond/consumerd/relayd paths, channel defaults, agent/logging domain names, network ports, health intervals, trace archive names, thread stack size; declarations for `default_get_*` and `default_pthread_attr()`.
- Dependencies/integration/risks: this is ABI/config glue between build-time `CONFIG_*` values and runtime code; many macros encode filesystem layout and protocol expectations, so changing them has wide behavioral impact; comments note several values must remain powers of two or be kept in sync with help/docs.
