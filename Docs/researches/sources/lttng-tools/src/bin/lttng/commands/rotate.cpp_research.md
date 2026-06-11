# Research: sources/lttng-tools/src/bin/lttng/commands/rotate.cpp

Source group: `group-007326-06ff03e7b4d4`
Grouped report: `Docs/researches/groups/group-007326-06ff03e7b4d4_research.md`

## `sources/lttng-tools/src/bin/lttng/commands/rotate.cpp`
Purpose: implements `lttng rotate`, requesting a session trace-chunk rotation and optionally waiting for completion.

Important symbols/configuration:
- Options: `--no-wait`, `--help`, `--list-options`.
- `rotate_tracing()` calls `lttng_rotate_session`, polls `lttng_rotation_handle_get_state()` unless `--no-wait`, then prints archive location or MI rotation result.
- Uses `DEFAULT_DATA_AVAILABILITY_WAIT_TIME_US` sleep interval while waiting.

Dependencies:
- Rotation APIs, MI writer, sessiond communication constants, `print_trace_archive_location()` helper from command infra.

Integration role:
- Runtime control command for session archival rotation; integrates with both human and MI output styles.

Risks:
- Polling loop is simple and synchronous; slow or stuck rotations keep the CLI blocked unless `--no-wait`.
- Handles `LTTNG_ERR_SESSION_NOT_STARTED` as warning, but many other daemon failures map directly to generic errors.
- Output behavior differs by rotation state; only completed rotations try to resolve archive location.

Study notes:
- The command surface is small; most complexity is in rotation state handling.
- Useful companion to session auto-rotation display logic in `list-human.cpp`/`list-mi.cpp`.
