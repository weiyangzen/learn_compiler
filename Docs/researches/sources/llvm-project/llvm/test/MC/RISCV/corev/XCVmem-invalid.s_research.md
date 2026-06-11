# Research: sources/llvm-project/llvm/test/MC/RISCV/corev/XCVmem-invalid.s

Source group: `group-006934-b1ecbb3495dc`
Grouped report: `Docs/researches/groups/group-006934-b1ecbb3495dc_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/corev/XCVmem-invalid.s`
Purpose: negative syntax/operand validation for CORE-V post-increment load/store instructions.

Important symbols/configuration: assembled with `+xcvmem`; covers load/store families `cv.lb/lbu/lh/lhu/lw/sb/sh/sw`, checking:
- invalid register operands
- immediate range `[-2048, 2047]`
- malformed parenthesized address syntax
- wrong register class in base position (`f0`, `f1`)
- missing and extra operands

Dependencies/integration: diagnostics test only.

Risks: this file depends on very specific parser error locations (`:[[@LINE-1]]:col:`), making it more fragile than message-only tests. It also exercises two related syntaxes, `(rs1), imm/reg` and `reg(rs1)`, so parser refactors may shift which branch emits the error.

Study notes: the valid companion shows these instructions support both explicit post-increment and indexed-address spellings; this invalid file is the best source for boundary conditions and parse failures.
