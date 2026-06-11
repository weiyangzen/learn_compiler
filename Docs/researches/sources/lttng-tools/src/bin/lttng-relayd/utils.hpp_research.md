# Research: sources/lttng-tools/src/bin/lttng-relayd/utils.hpp

Source group: `group-007315-4ad6eae31ee3`
Grouped report: `Docs/researches/groups/group-007315-4ad6eae31ee3_research.md`

## `sources/lttng-tools/src/bin/lttng-relayd/utils.hpp`
- Purpose: declarations for relayd-specific path/rundir helpers.
- Important symbols/config:
  - `create_output_path()`, `create_lttng_rundir_with_perm()`.
- Dependencies:
  - None beyond implementation.
- Integration role:
  - Shared by main, session, and listener code.
- Risks:
  - No explicit error-type contract beyond returned `char *` and throwing implementation.
- Study notes:
  - Straightforward header.
