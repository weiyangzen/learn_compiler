# Research: sources/sysprof/src/libsysprof/sysprof-elf-symbolizer.c

Source group: `group-007635-8233c2edefb6`
Grouped report: `Docs/researches/groups/group-007635-8233c2edefb6_research.md`

## `sources/sysprof/src/libsysprof/sysprof-elf-symbolizer.c`
- Purpose: `SysprofSymbolizer` implementation that maps user-space addresses to ELF symbols using mmaps and mount namespaces.
- Key symbols: `sysprof_elf_symbolizer_symbolize()` resolves `SysprofDocumentMmap`, computes file-relative address, loads ELF via `SysprofElfLoader`, reads symbol/range, clamps to mapped region, and returns `_sysprof_symbol_new(...)`; loader-backed properties proxy `debug-dirs` and `external-debug-dirs`.
- Dependencies/integration: depends on document process info/address layouts, mmap document frames, ELF loader/parser stack, shared string interning, and the base symbolizer interface.
- Risks/study notes: intentionally ignores JIT addresses and non-user contexts; symbol ranges are sanitized because ELF ranges can exceed mapped intervals; no fallback symbol is emitted here, so higher layers must combine multiple symbolizers.
