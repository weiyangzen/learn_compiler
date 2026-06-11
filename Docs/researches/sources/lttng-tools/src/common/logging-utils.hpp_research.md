# Research: sources/lttng-tools/src/common/logging-utils.hpp

Source group: `group-007334-de36b144bfc1`
Grouped report: `Docs/researches/groups/group-007334-de36b144bfc1_research.md`

## `sources/lttng-tools/src/common/logging-utils.hpp`
- Purpose: declares the system-information logging helper in namespace `lttng::logging`.
- Important symbols: `void log_system_information(lttng_error_level error_level);`.
- Dependencies/integration: includes `common/error.hpp` for the logging level type and pairs directly with the `.cpp`.
- Risks/study notes: header is trivial; the interesting behavior lives entirely in the implementation and the logging macros.
