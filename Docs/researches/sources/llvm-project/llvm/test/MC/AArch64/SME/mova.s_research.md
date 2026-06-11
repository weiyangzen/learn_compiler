# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/mova.s

Source group: `group-006713-61ce7368080c`
Grouped report: `Docs/researches/groups/group-006713-61ce7368080c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/mova.s`
- Purpose: large positive coverage set for `mova` and its `mov` aliases in both tile-to-vector and vector-to-tile directions.
- Important symbols/config: covers all element widths `.b/.h/.s/.d/.q`, both horizontal and vertical tiles, many tile-number ranges (`za0` up to `za15` depending on width), and alias canonicalization to `mov` in disassembly.
- Dependencies/integration: heavy integration test for assembler matching, encoder bitfields, disassembler pretty-printing, and alias lowering.
- Risks/study notes: this file is effectively the reference matrix for SME tile/vector move encodings; disassembly intentionally normalizes `mova` back to `mov`.
