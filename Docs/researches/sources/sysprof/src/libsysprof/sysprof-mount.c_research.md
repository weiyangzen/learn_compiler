# Research: sources/sysprof/src/libsysprof/sysprof-mount.c

Source group: `group-007636-3835035f8c79`
Grouped report: `Docs/researches/groups/group-007636-3835035f8c79_research.md`

## `sources/sysprof/src/libsysprof/sysprof-mount.c`
Purpose: parses mount metadata and exposes read-only accessors plus superblock-option lookup. Important symbols/config: `_sysprof_mount_new_for_mountinfo()` parses `/proc/*/mountinfo` with `g_strsplit(..., 20)` and interns strings through `SysprofStrings`; `sysprof_mount_get_superblock_option()` manually scans comma-separated options; `_sysprof_mount_get_relative_path()` validates prefix membership. Dependencies: stdio/`sscanf`, GLib strings, `GRefString`. Integration: mount objects feed namespace translation and overlay resolution. Risks/study notes: `_sysprof_mount_new_for_overlay()` accepts `layer` but never stores it, which weakens later sort semantics; getters mostly return raw fields without `g_return_*`; mountinfo parsing assumes expected token structure and stops after first `"-"` separator.
