# Research: sources/llvm-project/llvm/test/MC/Mips/macro-sle.s

Source group: `group-006922-b09a8554843b`
Grouped report: `Docs/researches/groups/group-006922-b09a8554843b_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/macro-sle.s`
- Purpose: tests `sle/sleu` pseudo lowering.
- Key config: MIPS1 and MIPS64 both supported.
- Important symbols: `slt/sltu` with reversed ordering, then `xori 1`; immediate forms synthesize constants with `addiu`.
- Integration role: verifies “less or equal” as negated `>`.
- Risks/study notes: like `sge`, boolean inversion is explicit; immediate forms show when scratch `$1` is necessary.
