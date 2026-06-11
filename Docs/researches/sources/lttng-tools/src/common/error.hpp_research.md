# Research: sources/lttng-tools/src/common/error.hpp

Source group: `group-007331-0fbf11b10e4a`
Grouped report: `Docs/researches/groups/group-007331-0fbf11b10e4a_research.md`

## `sources/lttng-tools/src/common/error.hpp`
- Purpose: central logging/error macro layer for stdout/stderr, verbosity gating, colored warnings/errors, `PERROR` wrappers, and fmt-backed helpers.
- Important symbols: `enum lttng_error_level`, `__lttng_print_check_opt`, `ERR/WARN/DBG/...` macros, GNU/XSI `strerror_r` handling, `LOG_FMT`/`DBG_FMT`/etc.
- Dependencies/integration/risks: depends on `_GNU_SOURCE`, TLS thread naming, formatting support, and global options like `lttng_opt_quiet`; macros capture file/line/function for non-TUI mode; formatting failures are fatal via `die_formatting_exception`, so malformed format strings abort.
