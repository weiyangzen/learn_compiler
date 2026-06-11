# Research: sources/llvm-project/llvm/test/MC/RISCV/corev/XCVmem-valid.s

Source group: `group-006934-b1ecbb3495dc`
Grouped report: `Docs/researches/groups/group-006934-b1ecbb3495dc_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/corev/XCVmem-valid.s`
Purpose: positive encoding/disassembly coverage for CORE-V post-incrementing memory ops.

Important symbols/configuration: uses `+xcvmem`; for each load/store width, it tests:
- immediate post-increment form `cv.op rd/rs2, (rs1), imm`
- register post-increment form `cv.op ..., (rs1), rsX`
- indexed form `cv.op ..., rsX(rs1)`
with representative immediates `0` and `2047`.

Dependencies/integration: standard encoding + objdump round-trip + extension gating.

Risks: this file asserts exact opcode distinctions among many similar mnemonics, so it is valuable but dense. It does not cover negative immediates in positive paths, even though invalid tests show the signed range.

Study notes: the opcode pattern is systematic across widths and signedness, making this a useful visible map of the extension’s memory sub-encoding scheme.
