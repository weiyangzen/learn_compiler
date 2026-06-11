# Research: sources/lttng-tools/src/bin/lttng-relayd/utils.cpp

Source group: `group-007315-4ad6eae31ee3`
Grouped report: `Docs/researches/groups/group-007315-4ad6eae31ee3_research.md`

## `sources/lttng-tools/src/bin/lttng-relayd/utils.cpp`
- Purpose: relayd-specific filesystem path helpers for output directory selection and LTTng rundir creation with ownership/permissions.
- Important symbols/config:
  - `create_output_path()` chooses auto mode (`$HOME/lttng-traces/...`) vs explicit `opt_output_path`.
  - `create_lttng_rundir_with_perm()` creates/chowns/chmods run directories, using `tracing_group_name` when running as root.
- Dependencies:
  - Relay globals (`opt_output_path`, `tracing_group_name`) plus common path, exception, and group-id helpers.
- Integration role:
  - `main.cpp` uses `create_output_path()` for fd-tracker unlink area and session output roots.
  - Listener thread uses `create_lttng_rundir_with_perm()` before publishing dynamic port files.
- Risks:
  - Throws exceptions on rundir failures; callers must tolerate that.
  - Root-only permission logic changes group ownership and mode, so group-name configuration directly affects visibility.
- Study notes:
  - Small file, but it explains where relay output defaults come from.
