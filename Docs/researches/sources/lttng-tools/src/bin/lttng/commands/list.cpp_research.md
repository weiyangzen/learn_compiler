# Research: sources/lttng-tools/src/bin/lttng/commands/list.cpp

Source group: `group-007326-06ff03e7b4d4`
Grouped report: `Docs/researches/groups/group-007326-06ff03e7b4d4_research.md`

## `sources/lttng-tools/src/bin/lttng/commands/list.cpp`
Purpose: top-level `lttng list` command parser and dispatcher.

Important symbols/configuration:
- Global popt option state: domain flags, `--channel`, `--fields`, `--syscall`, `--no-truncate`, `--mem-usage`, `--style`.
- `make_config()` parses CLI into `list_cmd_config`, validates combinations, and resolves style/memory-usage enums.
- `cmd_list()` chooses backend:
  - MI: `list_mi`
  - human legacy: `list_human_legacy` if `LTTNG_LIST_LEGACY=1`
  - default human: `list_human`

Dependencies:
- `popt`, `list-common.hpp`, both list backends, legacy backend, and common helpers/macros.

Integration role:
- Sole CLI entry point for the listing feature.
- Bridges shell arguments to a backend-neutral configuration struct.

Risks:
- Global option variables are file-static and rely on process-level command invocation model.
- `--syscall` is only checked against `--kernel`; other surprising combinations largely defer to backend behavior.
- Error text for invalid `--style` has an extra closing `)`.

Study notes:
- This file contains policy and routing, not data retrieval.
- The presence of `LTTNG_LIST_LEGACY` shows active migration between old and new human output codepaths.
