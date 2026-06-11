# Research: sources/llvm-project/llvm/test/DebugInfo/Symbolize/ELF/riscv-temporary-symbol.s

Source group: `group-006707-449b44b17afc`
Grouped report: `Docs/researches/groups/group-006707-449b44b17afc_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/Symbolize/ELF/riscv-temporary-symbol.s`
- Purpose: ensure temporary assembler-generated `.L0` symbols from `.file`/`.loc`/CFI machinery are ignored by the symbolizer.
- Important symbols/config: `llvm-readelf -s` asserts a local empty-name `.L0` at address `4`; symbolizer queries `0` and `4` should still resolve to `foo`.
- Dependencies/integration: covers interaction between symbolizer and assembler-generated local NOTYPE symbols.
- Risks/study notes: the second query intentionally targets an address at or beyond the temporary symbol to prevent accidental selection of the empty-name local.
