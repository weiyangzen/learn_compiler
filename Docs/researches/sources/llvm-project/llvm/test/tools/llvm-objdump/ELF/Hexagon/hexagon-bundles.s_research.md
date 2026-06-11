# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/Hexagon/hexagon-bundles.s

Source group: `group-007186-007f186b4a90`
Grouped report: `Docs/researches/groups/group-007186-007f186b4a90_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/Hexagon/hexagon-bundles.s`
Purpose: exercises Hexagon packet/bundle printing, branch targets, endloop markers, inline relocations, and multi-instruction packet formatting. Important symbols are `target1`, `target2`, `sym`, packet braces, and relocations `R_HEX_B32_PCREL_X`/`R_HEX_B22_PCREL_X`. Integration role is verifying Hexagon-specific disassembly presentation, not just decoding; risk is packet-layout formatting brittleness.
