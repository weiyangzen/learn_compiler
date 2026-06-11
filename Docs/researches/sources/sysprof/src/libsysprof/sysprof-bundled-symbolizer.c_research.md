# Research: sources/sysprof/src/libsysprof/sysprof-bundled-symbolizer.c

Source group: `group-007633-5c91ac14cdfc`
Grouped report: `Docs/researches/groups/group-007633-5c91ac14cdfc_research.md`

## `sources/sysprof/src/libsysprof/sysprof-bundled-symbolizer.c`
- Purpose: symbolizer that reads a bundled `__symbols__` file from a `SysprofDocument` and resolves addresses via binary search.
- Important symbols/config: `prepare_async()` loads file bytes, `decode()` walks packed records until a zero sentinel, `symbolize()` searches by `(pid, addr)` and constructs `SysprofSymbol` with kind inference from context/name.
- Dependencies/integration: relies on `SysprofDocument`, `SysprofDocumentFile`, private symbol constructors, and the packed format above; designed for pre-bundled symbols rather than live ELF lookup.
- Risks/study notes: `decode()` mutates `GBytes` contents when endianness differs by casting away const, so correctness depends on mutable backing; offset bounds are checked before dereferencing strings, which is the main safety guard.
