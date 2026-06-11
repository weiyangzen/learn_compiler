# Research: sources/sysprof/src/sysprof/sysprof-greeter.c

Source group: `group-007640-0eb29006387d`
Grouped report: `Docs/researches/groups/group-007640-0eb29006387d_research.md`

## `sources/sysprof/src/sysprof/sysprof-greeter.c`
Purpose: main recording-launch window (`AdwWindow`) for configuring a `SysprofRecordingTemplate`, starting captures to memory/file, and opening existing captures. Important symbols: `SysprofGreeter` template children mirror UI controls; `sysprof_greeter_create_profiler()` copies UI state into the template, persists it via `_get_default_state_file()`, then calls `sysprof_recording_template_apply()`. Dependencies: GTK/Adwaita templates, `SysprofProfiler`, `SysprofRecordingTemplate`, `SysprofRecordingPad`, `sysprof_power_profiles_new()`, stack-size/power-profile helpers, file dialogs. Integration role: entrypoint between configuration UI and actual recording/session loading; it also seeds persisted defaults back into the UI on init. Risks/study notes: many TODO/error paths silently return; `choose_file_for_record_cb()` appears to recurse by reusing itself as the alert callback, which is worth verifying in the `.ui`/dialog flow; environment validation is strict ASCII-ish `KEY=VALUE` checking; user-stack controls are hidden on non-x86.
