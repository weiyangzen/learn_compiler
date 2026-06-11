# Research: sources/sysprof/src/libsysprof/sysprof-mount-namespace.c

Source group: `group-007636-3835035f8c79`
Grouped report: `Docs/researches/groups/group-007636-3835035f8c79_research.md`

## `sources/sysprof/src/libsysprof/sysprof-mount-namespace.c`
Purpose: maintains namespace mount/device state and translates namespace paths into host paths. Important symbols/config: implements `GListModel` over `mounts`; sorts mounts with `gtk_tim_sort()` by overlay priority, descending mount-point length, then layer; `translate()` handles overlay mounts via `lowerdir`/`upperdir`, normal mounts via matched `SysprofMountDevice`, and falls back to passthrough when no match exists. Dependencies: GIO `GListModel`, private `SysprofMount` fields, timsort helper, GLib path/string utilities. Integration: central bridge from recorded process mount layout to files accessible to local symbolizers/readers. Risks/study notes: `copy()` only duplicates `devices`, not `mounts`, so a copied namespace cannot translate until mounts are repopulated; `find_device()` ignores `/sysroot` subvolume mounts by convention; `relative_path` is stripped but otherwise unused in device matching.
