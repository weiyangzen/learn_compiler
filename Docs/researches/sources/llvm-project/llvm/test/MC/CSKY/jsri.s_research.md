# Research: sources/llvm-project/llvm/test/MC/CSKY/jsri.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/CSKY/jsri.s`
Purpose: checks `jsri` expansion for symbol, section, local-label, and absolute-address operands. Important symbols are `lnk`, `.data`, `.J1..J3`, and the emitted literal words/`R_CKCORE_ADDR32` relocations; integration is indirect-call pseudo lowering, with risk around folding local-label cases into branch forms vs literal loads.
