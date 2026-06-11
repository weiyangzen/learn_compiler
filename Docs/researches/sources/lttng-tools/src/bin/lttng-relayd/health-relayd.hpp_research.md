# Research: sources/lttng-tools/src/bin/lttng-relayd/health-relayd.hpp

Source group: `group-007314-291b65429b16`
Grouped report: `Docs/researches/groups/group-007314-291b65429b16_research.md`

## `sources/lttng-tools/src/bin/lttng-relayd/health-relayd.hpp`
- Purpose: declares relayd-specific health types and the health-thread entry point.
- Important symbols: `LTTNG_RELAYD_HEALTH_ENV`; `enum health_type_relayd` enumerating dispatcher/worker/listener plus live dispatcher/worker/listener; `health_relayd` and `health_quit_pipe` globals.
- Dependencies/integration: builds on `lttng/health-internal.hpp`; the enum indexes the status bits returned by `health-relayd.cpp`.
- Risks/study notes: ABI between the enum order and `reply.ret_code` bit positions is implicit; reordering these values would affect client interpretation.
