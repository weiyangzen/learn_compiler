# Research: sources/lttng-tools/src/bin/lttng/exception.hpp

Source group: `group-007327-2d0f7f34e901`
Grouped report: `Docs/researches/groups/group-007327-2d0f7f34e901_research.md`

## `sources/lttng-tools/src/bin/lttng/exception.hpp`
- Declares CLI exception classes and convenience throw macros carrying `LTTNG_SOURCE_LOCATION()`.
- Key items are `LTTNG_THROW_CLI_NO_DEFAULT_SESSION`, `LTTNG_THROW_CLI_INVALID_USAGE`, and `LTTNG_THROW_CLI_SHOW_HELP_FAIL`, plus the three exception class declarations.
- Integration role is to standardize exception throwing across the CLI codebase. Study note: it couples CLI error handling to the shared exception infrastructure in `common/exception.hpp`.
