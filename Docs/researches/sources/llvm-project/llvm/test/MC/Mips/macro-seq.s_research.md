# Research: sources/llvm-project/llvm/test/MC/Mips/macro-seq.s

Source group: `group-006922-b09a8554843b`
Grouped report: `Docs/researches/groups/group-006922-b09a8554843b_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/macro-seq.s`
- Purpose: tests `seq` pseudo lowering for register/register, register/immediate, and unary forms on MIPS32 and MIPS64.
- Key config: compares CPU-dependent `addiu` vs `daddiu` when synthesizing negative immediates.
- Important symbols: `sltiu`, `xor/xori`, `lui`/`ori`, and zero-special cases.
- Integration role: captures boolean-equality synthesis patterns used by the assembler.
- Risks/study notes: equality against zero is optimized to `sltiu reg, src, 1`; large immediates require scratch `$1`.
