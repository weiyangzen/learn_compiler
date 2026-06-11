# Research: sources/sysprof/src/libsysprof/sysprof-power-profile.c

Source group: `group-007636-3835035f8c79`
Grouped report: `Docs/researches/groups/group-007636-3835035f8c79_research.md`

## `sources/sysprof/src/libsysprof/sysprof-power-profile.c`
Purpose: instrument that temporarily switches the system power profile during a recording and restores the prior profile afterward. Important symbols/config: construct-only `"id"` property, `list_required_policy()` for `org.freedesktop.UPower.PowerProfiles.switch-profile`, async `prepare` fiber that reads/sets `ActiveProfile`, and `record` future-finally cleanup that calls `restore_power_profile()`. Dependencies: system-bus D-Bus calls to UPower PowerProfiles, libdex, recording diagnostics. Integration: configuration instrument affecting system behavior around the record phase rather than generating samples. Risks/study notes: restore uses synchronous D-Bus from cleanup code; invalid/unavailable profiles merely emit diagnostics and allow recording to continue; code explicitly avoids `HoldProfile` due to reliability concerns noted in comments.
