# Research: sources/lttng-tools/src/common/error.cpp

Source group: `group-007331-0fbf11b10e4a`
Grouped report: `Docs/researches/groups/group-007331-0fbf11b10e4a_research.md`

## `sources/lttng-tools/src/common/error.cpp`
- Purpose: runtime logging support and human-readable mapping for `lttng_error_code`.
- Important symbols: TLS `error_log_time` and `logger_thread_name`; `log_add_time()`, `logger_set_thread_name()`, `error_get_str()`, `lttng_abort_on_error()`, and the large `lttng_error_code_str()` switch.
- Dependencies/integration/risks: backs the macros in `error.hpp`; honors `LTTNG_ABORT_ON_ERROR`; `error_get_str()` expects negative error-code convention and remaps out-of-range values to unknown; enum drift requires maintaining this exhaustive string table.
