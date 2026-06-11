# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/smullt.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/smullt.s`
Positive `smullt` coverage for direct and indexed encodings, with SVE2/SME requirement checks and non-SVE2 unknown disassembly. It plays the same role as `smullb.s` but for the top-half source selection, useful when comparing opcode-bit differences across the pair.
