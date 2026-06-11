# Research: sources/llvm-project/llvm/test/MC/Mips/macro-sgt.s

Source group: `group-006922-b09a8554843b`
Grouped report: `Docs/researches/groups/group-006922-b09a8554843b_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/macro-sgt.s`
- Purpose: tests `sgt/sgtu` pseudo lowering.
- Key config: runs on MIPS1 and MIPS64.
- Important symbols: reversed `slt/sltu` operand ordering; immediates use `addiu` synthesis into destination or scratch `$1`.
- Integration role: verifies “greater than” is implemented as flipped `<`.
- Risks/study notes: immediate forms clobber destination early by materializing the constant there when legal.
