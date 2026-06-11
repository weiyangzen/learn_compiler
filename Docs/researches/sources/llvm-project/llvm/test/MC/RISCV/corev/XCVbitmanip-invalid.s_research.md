# Research: sources/llvm-project/llvm/test/MC/RISCV/corev/XCVbitmanip-invalid.s

Source group: `group-006934-b1ecbb3495dc`
Grouped report: `Docs/researches/groups/group-006934-b1ecbb3495dc_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/corev/XCVbitmanip-invalid.s`
Purpose: negative operand validation for CORE-V bit-manipulation instructions.

Important symbols/configuration: assembled under `+xcvbitmanip`; exercises:
- immediate width/range checks for insert/extract/bit set-clear operations, mostly `[0, 31]`
- narrower selector range for `cv.bitrev`’s mode operand `[0, 3]`
- register-only forms such as `cv.extractr`, `cv.bclrr`, `cv.ror`, `cv.ff1`, `cv.fl1`, `cv.clb`, `cv.cnt`

Dependencies/integration: assembler diagnostics test only.

Risks: diagnostics are highly shape-sensitive, so any change to operand parsing order may alter which error message appears first. There is also minor trailing-space inconsistency in a few expected messages, which can make maintenance brittle.

Study notes: this file exposes two instruction families: immediate-field bit slicing (`extract`, `insert`, `bclr`, `bset`, `bitrev`) and register-driven variants (`extractr`, `insertr`, `bclrr`, `bsetr`, `ror`) plus bit-scan/count unary ops.
