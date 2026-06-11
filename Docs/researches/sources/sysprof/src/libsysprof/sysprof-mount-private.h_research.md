# Research: sources/sysprof/src/libsysprof/sysprof-mount-private.h

Source group: `group-007636-3835035f8c79`
Grouped report: `Docs/researches/groups/group-007636-3835035f8c79_research.md`

## `sources/sysprof/src/libsysprof/sysprof-mount-private.h`
Purpose: exposes the private in-memory layout and helpers for `SysprofMount`. Important symbols: struct fields for mount IDs, major/minor, root, mount point/source, fs type, superblock options, overlay flag, and `layer`; internal constructors for mountinfo and overlay; `_sysprof_mount_get_relative_path()`. Dependencies: public `sysprof-mount.h` plus `SysprofStrings` intern pool. Integration: lets other private code inspect overlay/layer fields directly and build mount objects from kernel text sources. Risk: private struct layout is relied on by `sysprof-mount-namespace.c`, so field changes are tightly coupled.
