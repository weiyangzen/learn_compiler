# Research: sources/llvm-project/llvm/test/MC/RISCV/corev/XCVelw-invalid.s

Source group: `group-006934-b1ecbb3495dc`
Grouped report: `Docs/researches/groups/group-006934-b1ecbb3495dc_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/corev/XCVelw-invalid.s`
Purpose: negative tests for CORE-V event load word (`cv.elw`) syntax and immediate range handling.

Important symbols/configuration: assembled with `+xcvelw`; checks invalid destination/base registers, out-of-range immediates beyond `[-2048, 2047]`, malformed addressing syntax, and missing operands.

Dependencies/integration: assembler diagnostics only.

Risks: coverage is narrow to one mnemonic because the extension surface shown here is effectively a single instruction/pseudo pair. Parser wording changes around address syntax could make this brittle.

Study notes: this clarifies that the base instruction expects classic load syntax `cv.elw rd, imm(rs1)` and rejects the post-increment forms used by `XCVmem`.
