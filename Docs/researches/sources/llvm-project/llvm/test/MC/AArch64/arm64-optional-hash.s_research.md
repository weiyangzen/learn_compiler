# Research: sources/llvm-project/llvm/test/MC/AArch64/arm64-optional-hash.s

Source group: `group-006745-d0abbcdc5857`
Grouped report: `Docs/researches/groups/group-006745-d0abbcdc5857_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-optional-hash.s`
- Purpose: checks parser tolerance for omitted `#` markers and other optional syntactic sugar in immediates, shifts, extends, barriers, and memory operands.
- Important symbols/config: examples include `add sp, sp, 32`, `adds x3, x4, 1024, lsl 12`, `uxtx 0`, `dmb 3`, and bracketed memory operands without `#`.
- Dependencies: AArch64 operand parser normalization and constant-expression handling (`(0x54321) >> 16`).
- Integration role: protects assembler compatibility with looser accepted syntax while still canonicalizing output to the standard printed form.
- Risks: mostly parser-facing; failures may come from formatting changes rather than encoding bugs.
- Study notes: the `CHECK-COUNT-2` lines show two equivalent constant-expression spellings must collapse to the same `movz` encoding.
