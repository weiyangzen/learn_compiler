# Research: sources/sysprof/src/libsysprof/sysprof-bundled-symbolizer-private.h

Source group: `group-007633-5c91ac14cdfc`
Grouped report: `Docs/researches/groups/group-007633-5c91ac14cdfc_research.md`

## `sources/sysprof/src/libsysprof/sysprof-bundled-symbolizer-private.h`
- Purpose: private packed on-disk/in-resource symbol record layout used by the bundled symbolizer.
- Important symbols/config: `SysprofPackedSymbol` is explicitly 1-byte aligned and stores address range, pid, string offsets, and tag offset.
- Dependencies/integration: consumed by `sysprof-bundled-symbolizer.c` when decoding `__symbols__` payloads.
- Risks/study notes: struct packing is binary-format relevant; field order and alignment are effectively part of the bundled-symbol blob ABI.
