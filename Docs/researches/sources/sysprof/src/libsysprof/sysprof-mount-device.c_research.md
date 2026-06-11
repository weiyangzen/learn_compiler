# Research: sources/sysprof/src/libsysprof/sysprof-mount-device.c

Source group: `group-007636-3835035f8c79`
Grouped report: `Docs/researches/groups/group-007636-3835035f8c79_research.md`

## `sources/sysprof/src/libsysprof/sysprof-mount-device.c`
Purpose: implements the device wrapper with read-only GObject properties and simple getters. Important symbols/config: `_SysprofMountDevice` stores three `GRefString *`; `finalize()` releases them; `get_property()` exposes `"fs-spec"`, `"mount-point"`, and `"subvolume"`. Dependencies: GLib object/property system. Integration: instances are appended into `SysprofMountNamespace::devices` and later matched against `SysprofMount`. Risks: `sysprof_mount_device_new()` assigns incoming refstrings directly without `g_ref_string_acquire()`, so callers must pass owned references; there are no construct properties/setters, so mutation is intentionally out-of-band.
