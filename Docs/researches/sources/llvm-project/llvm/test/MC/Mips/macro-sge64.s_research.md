# Research: sources/llvm-project/llvm/test/MC/Mips/macro-sge64.s

Source group: `group-006922-b09a8554843b`
Grouped report: `Docs/researches/groups/group-006922-b09a8554843b_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/macro-sge64.s`
- Purpose: 64-bit immediate extension of `sge/sgeu` pseudo testing.
- Key config: MIPS32 must reject with missing CPU feature; MIPS64 must synthesize `0x100000000`.
- Important symbols: `ori 32768` + `dsll 17` to build `1<<32`, then `slt/sltu` plus `xori 1`.
- Integration role: validates that 64-bit immediates in comparison pseudos are gated on 64-bit ISA support.
- Risks/study notes: tests both binary and unary pseudo forms; rejection message is part of the contract.
