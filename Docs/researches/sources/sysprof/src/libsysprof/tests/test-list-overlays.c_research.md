# Research: sources/sysprof/src/libsysprof/tests/test-list-overlays.c

Source group: `group-007637-5e495b8cb239`
Grouped report: `Docs/researches/groups/group-007637-5e495b8cb239_research.md`

## `sources/sysprof/src/libsysprof/tests/test-list-overlays.c`
- CLI that inspects process mounts and prints overlay filesystem details, optionally filtered by PID.
- Important API usage: `sysprof_document_process_list_mounts()`, `sysprof_mount_get_superblock_option()` for `lowerdir`, `upperdir`, `workdir`.
- Study note: useful for container/filesystem namespace analysis tied to symbol resolution and path remapping.
