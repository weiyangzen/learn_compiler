# Research: sources/sysprof/src/libsysprof/sysprof-elf-private.h

Source group: `group-007635-8233c2edefb6`
Grouped report: `Docs/researches/groups/group-007635-8233c2edefb6_research.md`

## `sources/sysprof/src/libsysprof/sysprof-elf-private.h`
- Purpose: private object contract for parsed ELF binaries.
- Key symbols: constructors and queries for file, build-id, nick, debug link, symbol lookup by address, debug-link chaining, and inode/build-id matching.
- Dependencies/integration: consumed by ELF loader and ELF symbolizer only; hides parser implementation details.
- Risks/study notes: address lookup API returns demangled/copied strings and optional begin/end ranges, so callers own the returned symbol name.
