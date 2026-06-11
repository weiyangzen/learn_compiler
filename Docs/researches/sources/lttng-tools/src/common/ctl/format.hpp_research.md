# Research: sources/lttng-tools/src/common/ctl/format.hpp

Source group: `group-007331-0fbf11b10e4a`
Grouped report: `Docs/researches/groups/group-007331-0fbf11b10e4a_research.md`

## `sources/lttng-tools/src/common/ctl/format.hpp`
- Purpose: `fmt::formatter` specializations for many LTTng control/ABI enums and objects so logs/debug output can stringify `lttng_*` values uniformly.
- Important symbols: enum formatters for `lttng_buffer_type`, `lttng_domain_type`, `lttng_loglevel_type`, `lttng_condition_type`, `lttng_action_type`, `lttng_error_code`; object formatters for `lttng_event_rule`, `lttng_condition`, `lttng_action`; helper serializers in `fmt::details` for event expressions, log level rules, probe locations, and rate policies.
- Dependencies/integration/risks: depends heavily on liblttng getter APIs from `<lttng/lttng.h>` and `lttng_strerror`; formatting logic mirrors wire/API model coverage, but several switches `abort()` or fall back to `"UNKNOWN"` if enums drift, so new ABI values require synchronized formatter updates.
