# Research: sources/sysprof/src/libsysprof/sysprof-dbus-monitor.c

Source group: `group-007633-5c91ac14cdfc`
Grouped report: `Docs/researches/groups/group-007633-5c91ac14cdfc_research.md`

## `sources/sysprof/src/libsysprof/sysprof-dbus-monitor.c`
- Purpose: instrument that spawns `dbus-monitor --profile --binary`, reads raw D-Bus message bytes, and records them as capture frames.
- Important symbols/config: supports either explicit bus address or `G_BUS_TYPE_SESSION/SYSTEM`; enforces `MAX_EMBEDDABLE_MESSAGE_SIZE` and tags oversized messages with `SYSPROF_CAPTURE_DBUS_FLAGS_MESSAGE_TOO_LARGE`.
- Dependencies/integration: depends on external `dbus-monitor` executable, `g_dbus_message_bytes_needed()` for framing, subprocess stdout piping, and capture writer DBus APIs.
- Risks/study notes: tool availability and output compatibility are external dependencies; system-bus policy handling is explicitly incomplete in `list_required_policy()`.
