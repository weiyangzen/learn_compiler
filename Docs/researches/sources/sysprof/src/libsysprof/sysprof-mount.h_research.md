# Research: sources/sysprof/src/libsysprof/sysprof-mount.h

Source group: `group-007636-3835035f8c79`
Grouped report: `Docs/researches/groups/group-007636-3835035f8c79_research.md`

## `sources/sysprof/src/libsysprof/sysprof-mount.h`
Purpose: public API surface for inspecting a parsed mount. Important symbols: final type declaration and getters for device IDs, hierarchy IDs, root/mount point/source, fs type, and superblock options. Dependencies: `glib-object.h` and `sysprof-capture.h` for availability macros. Integration: public consumers can examine mount metadata without using private constructors. Study note: `sysprof_mount_get_superblock_option()` returns a newly allocated `char *`, unlike the other borrowed-string getters.
