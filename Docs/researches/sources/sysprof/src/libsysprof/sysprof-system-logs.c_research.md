# Research: sources/sysprof/src/libsysprof/sysprof-system-logs.c

Source group: `group-007637-5e495b8cb239`
Grouped report: `Docs/researches/groups/group-007637-5e495b8cb239_research.md`

## `sources/sysprof/src/libsysprof/sysprof-system-logs.c`
- Implements a `SysprofInstrument` that records journald messages into the capture when `HAVE_LIBSYSTEMD` is enabled.
- Important pieces: `journal_get_data()`, `sysprof_system_logs_callback()` mapping journal priorities to GLib log levels, and `sysprof_system_logs_record()` attaching a `sysprof_journald_source`.
- Integration role: streams system logs into the recording via `sysprof_capture_writer_add_log()`.
- Risks/study notes: unsupported platforms degrade to a diagnostic instead of failure; time conversion uses `monotonic_usec * 1000` to produce nanoseconds.
