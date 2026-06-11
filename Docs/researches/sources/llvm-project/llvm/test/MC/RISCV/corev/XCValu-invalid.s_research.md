# Research: sources/llvm-project/llvm/test/MC/RISCV/corev/XCValu-invalid.s

Source group: `group-006934-b1ecbb3495dc`
Grouped report: `Docs/researches/groups/group-006934-b1ecbb3495dc_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/corev/XCValu-invalid.s`
Purpose: negative parser/validator coverage for CORE-V ALU (`+xcvalu`) instructions.

Important symbols/configuration: assembled with `llvm-mc -triple=riscv32 --mattr=+xcvalu`; checks operand-count failures, invalid register operands such as literal `0` in register positions, and immediate range enforcement for the saturating/rounding forms (`[0, 31]`).

Dependencies/integration: pure assembler diagnostics test using `FileCheck --check-prefixes=CHECK-ERROR`; complements the valid XCValu encoding file.

Risks: this file is exhaustive but repetitive, so it is easy for instruction additions/renames to leave gaps or stale diagnostics. It also reveals alias policy indirectly: `cv.slet`/`cv.sletu` appear here as accepted instruction families for error testing, while the valid file shows canonical output may normalize to `cv.sle`/`cv.sleu`.

Study notes: good map of operand classes in this extension:
- 2-register unary ops like `cv.abs`, `cv.extbz`, `cv.extbs`, `cv.exths`, `cv.exthz`
- 3-register ops like `cv.max`, `cv.min`, `cv.addnr`
- 3-register-plus-immediate ops with 5-bit immediates like `cv.addrn`, `cv.subun`
