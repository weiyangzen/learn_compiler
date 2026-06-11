# Research: sources/sysprof/src/libsysprof/tests/read-build-id.c

Source group: `group-007637-5e495b8cb239`
Grouped report: `Docs/researches/groups/group-007637-5e495b8cb239_research.md`

## `sources/sysprof/src/libsysprof/tests/read-build-id.c`
- Simple ELF inspection CLI around `elfparser.h`.
- Important symbols: `elf_parser_new()`, `elf_parser_get_build_id()`, `elf_parser_get_debug_link()`, and CRC output.
- Study note: useful as a binary-tooling sanity check for ELF metadata resolution paths.
