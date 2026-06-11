# Research: sources/sysprof/src/libsysprof/sysprof-mount-device-private.h

Source group: `group-007636-3835035f8c79`
Grouped report: `Docs/researches/groups/group-007636-3835035f8c79_research.md`

## `sources/sysprof/src/libsysprof/sysprof-mount-device-private.h`
Purpose: internal immutable-ish `GObject` wrapper for host mount-device facts (`fs_spec`, `mount_point`, `subvolume`). Important symbols: `SysprofMountDevice`, `sysprof_mount_device_new()`, and three getters. Dependencies: `glib-object.h` and `GRefString`-backed strings. Integration: consumed by mount-namespace translation code to map namespace mounts back onto host-visible paths. Risk/study note: this is private API only; constructor signature suggests ownership-sensitive `GRefString *` passing.
