# Research: sources/llvm-project/llvm/test/MC/Mips/macro-sge.s

Source group: `group-006922-b09a8554843b`
Grouped report: `Docs/researches/groups/group-006922-b09a8554843b_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/macro-sge.s`
- Purpose: tests `sge`/`sgeu` pseudo expansion for 32-bit immediates and register forms.
- Key config: runs on MIPS1 and MIPS64, but instruction patterns are shared except where immediates need synthesis.
- Important symbols: `slt/sltu`, `slti/sltiu`, `xori 1`, and `lui`/scratch `$1` for `0x10000`.
- Integration role: verifies “greater or equal” is implemented as negated `<`.
- Risks/study notes: unary forms (`sge $4, imm`) use scratch `$1`; boolean inversion via `xori 1` is the core pattern.
