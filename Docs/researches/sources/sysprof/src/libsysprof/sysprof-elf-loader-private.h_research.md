# Research: sources/sysprof/src/libsysprof/sysprof-elf-loader-private.h

Source group: `group-007635-8233c2edefb6`
Grouped report: `Docs/researches/groups/group-007635-8233c2edefb6_research.md`

## `sources/sysprof/src/libsysprof/sysprof-elf-loader-private.h`
- Purpose: private loader API for resolving ELF images and associated debug info.
- Key symbols: `SysprofElfLoader` final type; properties/getters/setters for `debug_dirs` and `external_debug_dirs`; `sysprof_elf_loader_load()` with mount namespace, build-id, and inode matching inputs.
- Dependencies/integration: coupled to `SysprofElf` parser objects and `SysprofMountNamespace` path translation.
- Risks/study notes: private header signals this loader is an internal symbolization building block rather than stable API.
