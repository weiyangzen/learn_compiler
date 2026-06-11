# Research: sources/llvm-project/llvm/test/MC/RISCV/corev/XCVmac-invalid.s

Source group: `group-006934-b1ecbb3495dc`
Grouped report: `Docs/researches/groups/group-006934-b1ecbb3495dc_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/corev/XCVmac-invalid.s`
Purpose: negative coverage for CORE-V multiply-accumulate instructions.

Important symbols/configuration: assembled with `+xcvmac`; checks register placement errors, missing/extra operands, and 5-bit immediate range enforcement `[0, 31]` across many MAC/MUL/MSU families, including signed/unsigned and rounded/non-rounded variants.

Dependencies/integration: diagnostics-only companion to the valid XCVmac encoding test.

Risks: the file is long and repetitive; maintenance risk is omission or copy/paste drift when mnemonics evolve. It also encodes alias expectations indirectly because some base mnemonics in the valid file canonicalize to `...n` forms.

Study notes: visible instruction taxonomy:
- pure 3-register ops: `cv.mac`, `cv.msu`, `cv.mulhhs`, `cv.mulhhu`, `cv.muls`, `cv.mulu`
- 3-register-plus-shift/round-immediate ops: `...n`, `...rn`, `...un`, `...urn`, etc.
