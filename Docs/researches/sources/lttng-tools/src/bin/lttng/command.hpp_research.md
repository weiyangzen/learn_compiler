# Research: sources/lttng-tools/src/bin/lttng/command.hpp

Source group: `group-007324-5c439e7a1508`
Grouped report: `Docs/researches/groups/group-007324-5c439e7a1508_research.md`

## `sources/lttng-tools/src/bin/lttng/command.hpp`
- Purpose: central CLI command declarations, shared macros, and error-code definitions.
- Important symbols/configuration: `DECL_COMMAND` macro declares `cmd_*` entry points; `SHOW_HELP` / `SHOW_HELP_THROW` wrap embedded-help dispatch; `cmd_error_code` enumerates command result classes; `cmd_struct` maps names to function pointers.
- Dependencies/integration: includes CLI config/exception/utils helpers plus `lttng/lttng.h`; used by individual command implementation files.
- Risks/study notes: help behavior differs materially depending on `LTTNG_EMBED_HELP`; command implementations are expected to return `cmd_error_code`-compatible ints.
