# Research: sources/llvm-project/llvm/test/MC/Mips/mips-fpu-instructions.s

Source group: `group-006924-8f8ef532d532`
Grouped report: `Docs/researches/groups/group-006924-8f8ef532d532_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips-fpu-instructions.s`
- Purpose/coverage: positive syntax and encoding test for documented FPU arithmetic, compare, convert, and move/control instructions; runs both `mips32r2` and `mips64r2` with `-show-encoding -show-inst`.
- Integration/risk/study notes: anchors printed syntax, binary encodings, and a few ISA-dependent `MCInst` spellings such as `CVT_D32_W` vs `CVT_D64_W`; it also covers mixed FP/coprocessor move forms (`cfc1/ctc1/mfc0/mtc2/mfhc1/mthc1`, `luxc1/lwxc1/swxc1`), so regressions here usually indicate parser/printer opcode table drift.
