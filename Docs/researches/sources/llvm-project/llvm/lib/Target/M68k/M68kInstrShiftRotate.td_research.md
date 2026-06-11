# Research: sources/llvm-project/llvm/lib/Target/M68k/M68kInstrShiftRotate.td

Source group: `group-006527-57b10bcf341c`
Grouped report: `Docs/researches/groups/group-006527-57b10bcf341c_research.md`

## `sources/llvm-project/llvm/lib/Target/M68k/M68kInstrShiftRotate.td`
Defines register/immediate shift and rotate instructions with a compact encoding template. `MxSREncoding`, `MxSR_DD`, `MxSR_DI`, and `MxSROp` generate `SHL/LSR/ASR/ROL/ROR` variants for 8/16/32-bit data-register destinations, with CCR defs and two-address constraints. It depends on `MxType*d` bundles and generic ISD nodes (`shl`, `srl`, `sra`, `rotl`, `rotr`); the visible risk is incomplete ISA coverage (`SWAP`, `ROXL`, `ROXR` still absent) and immediate validation restricted to `1..8` via fragments elsewhere.
