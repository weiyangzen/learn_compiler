# Research: sources/sysprof/src/libsysprof/sysprof-elf.c

Source group: `group-007635-8233c2edefb6`
Grouped report: `Docs/researches/groups/group-007635-8233c2edefb6_research.md`

## `sources/sysprof/src/libsysprof/sysprof-elf.c`
- Purpose: wraps an `ElfParser` instance as a GObject with symbol lookup, debug-link chaining, build-id/inode checks, and nickname heuristics.
- Key symbols/configuration: large `nick_table[]` maps common library SONAMEs to short display names; `sysprof_elf_new()` records `file_inode` and `text_offset`; `sysprof_elf_get_symbol_at_address_internal()` prefers recursively resolved debug-link ELF before local symbols and demangles `_Z`/`_R` names.
- Dependencies/integration: built atop `elfparser.h`; used by loader and ELF symbolizer; debug-link relation is another `SysprofElf`.
- Risks/study notes: nickname inference only handles `.so`-style basenames in the hardcoded table; `sysprof_elf_matches()` permits inode mismatch when either side is zero, so callers rely on build-id for stronger identity.
