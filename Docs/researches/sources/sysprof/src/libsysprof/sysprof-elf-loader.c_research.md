# Research: sources/sysprof/src/libsysprof/sysprof-elf-loader.c

Source group: `group-007635-8233c2edefb6`
Grouped report: `Docs/researches/groups/group-007635-8233c2edefb6_research.md`

## `sources/sysprof/src/libsysprof/sysprof-elf-loader.c`
- Purpose: locates, mmaps, parses, caches, and annotates ELF binaries plus `.gnu_debuglink`/build-id companions.
- Key symbols/configuration: default debug dirs `"/usr/lib/debug"` and `"/app/lib/debug"`; path cache `self->cache`; container detection via `/.flatpak-info` and `/run/.containerenv`; helper flow `sysprof_elf_loader_load()` -> `get_file_and_inode()` -> `sysprof_elf_new()` -> `sysprof_elf_loader_annotate()`.
- Dependencies/integration: uses `SysprofMountNamespace` translation, `SysprofElf` matching/debug-link APIs, host-container path rewriting, and GLib boxed `G_TYPE_STRV` properties. `SysprofElfSymbolizer` delegates all ELF resolution through this loader.
- Risks/study notes: cache keys by translated path, including negative-cache `NULL` entries; correctness depends on `sysprof_elf_matches()` for build-id/inode filtering; debug-link search order is heuristic; container path remapping is explicitly environment-specific and may miss non-Flatpak/non-Podman setups.
