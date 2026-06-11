# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/smax-diagnostics.s

Source group: `group-006720-9e2d1e549f6d`
Grouped report: `Docs/researches/groups/group-006720-9e2d1e549f6d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/smax-diagnostics.s`
- Purpose: negative diagnostics for SME2 `smax`.
- Important symbols/config: exact `FileCheck` matching of assembler error text under `+sme2`.
- Dependencies/coverage: visible failures cover malformed vector lists, pair-list alignment for `.d`, restricted scalar source register range (`z0..z15` for `.b` case), and suffix mismatch on the scalar operand.
- Integration role, risks, study notes: this file documents operand restrictions more than opcode behavior; note that the suffix-mismatch case currently trips the same restricted-register diagnostic, which is useful when tracing parser precedence.
