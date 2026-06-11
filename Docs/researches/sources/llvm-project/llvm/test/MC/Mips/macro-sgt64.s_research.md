# Research: sources/llvm-project/llvm/test/MC/Mips/macro-sgt64.s

Source group: `group-006922-b09a8554843b`
Grouped report: `Docs/researches/groups/group-006922-b09a8554843b_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/macro-sgt64.s`
- Purpose: 64-bit immediate coverage for `sgt/sgtu`.
- Key config: MIPS32 rejection vs MIPS64 acceptance, mirroring `macro-sge64.s`.
- Important symbols: `ori` + `dsll 17` build `0x100000000`; then `slt/sltu`.
- Integration role: locks 64-bit immediate pseudo support and diagnostics.
- Risks/study notes: unary forms need scratch `$1`; binary forms can synthesize directly into destination.
