# Research: sources/llvm-project/llvm/test/MC/RISCV/corev/XCVbitmanip.s

Source group: `group-006934-b1ecbb3495dc`
Grouped report: `Docs/researches/groups/group-006934-b1ecbb3495dc_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/corev/XCVbitmanip.s`
Purpose: positive encoding/disassembly coverage for CORE-V bit-manipulation instructions.

Important symbols/configuration: uses `riscv32`, `+xcvbitmanip`, encoding checks, object round-trip, and no-extension rejection. It samples low/mid/high immediates and multiple register classes across:
- immediate-field ops: `cv.extract`, `cv.extractu`, `cv.insert`, `cv.bclr`, `cv.bset`, `cv.bitrev`
- register-driven ops: `cv.extractr`, `cv.extractur`, `cv.insertr`, `cv.bclrr`, `cv.bsetr`, `cv.ror`
- unary ops: `cv.ff1`, `cv.fl1`, `cv.clb`, `cv.cnt`

Dependencies/integration: standard MC/objdump/FileCheck pipeline for extension-backed custom opcodes.

Risks: no symbolic or alias behavior is covered here; the emphasis is exact byte stability. If the extension gains aliases later, this file will not assert them.

Study notes: the three-register forms visibly share opcode families, while unary forms collapse the third source and change the low opcode bits; this is useful when correlating to backend tablegen encodings.
