# Research: sources/lttng-tools/src/bin/lttng/commands/reclaim_memory.cpp

Source group: `group-007326-06ff03e7b4d4`
Grouped report: `Docs/researches/groups/group-007326-06ff03e7b4d4_research.md`

## `sources/lttng-tools/src/bin/lttng/commands/reclaim_memory.cpp`
Purpose: implements `lttng reclaim-memory`, a newer command that asks the session daemon to reclaim user-space channel ring-buffer memory, optionally filtered by age and optionally asynchronous.

Important symbols/configuration:
- Argpar-based `parse_cli_args()` supports `--older-than`, `--userspace`, `--session`, `--all`, `--no-wait`.
- `reclaim_config` holds session, channels, domain, optional age threshold, and wait mode.
- `get_session_channel_names()` enumerates channels for validation/default targeting.
- `execute_reclaim()` starts a reclaim operation per channel via `lttng_reclaim_channel_memory`, optionally waits, then collects reclaimed and pending sub-buffer counts.
- Separate output paths: `run_and_print_human_readable()` and `run_and_print_machine_interface()`.

Dependencies:
- Newer C++ support types from `common/ctl/*`, `common/domain.hpp`, `argpar.hpp`, `fmt`-style formatting via `common/ctl/format.hpp`/`common/format.hpp`.
- Raw reclaim-memory LTTng APIs and MI writer.

Integration role:
- Unlike many older commands, this one uses exception-based CLI validation and typed control wrappers.
- Targets event record channels specifically; integrates with current channel/domain naming model.

Risks:
- Parser error message says one domain must be specified with `--kernel/--userspace`, but only `--userspace` is actually implemented in options.
- If neither `--all` nor explicit channel names are provided, config may target an empty channel set; human output handles this as “No event record channels to reclaim.”
- MI output writes custom element names like `"channels"`/`"channel"` rather than clearly standardized MI constants.

Study notes:
- This file is structurally newer than neighboring commands: typed config, RAII, exceptions, `argpar.hpp`, and explicit domain-class conversion.
- “Immediate” vs “deferred/pending” reclaimed sub-buffers is the core semantic distinction to track.
