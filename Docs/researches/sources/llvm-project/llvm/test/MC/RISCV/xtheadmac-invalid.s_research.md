# Research: sources/llvm-project/llvm/test/MC/RISCV/xtheadmac-invalid.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xtheadmac-invalid.s`
Negative operand-type tests for T-Head MAC instructions. It rejects memory syntax and immediates where plain register operands are required for `th.mula`, `th.muls`, `th.mulsh`, and `th.mulsw`. Integration role is basic parser validation for `xtheadmac`. Risk: there is no valid companion in the provided subset, so this file only tells us what is disallowed, not the exact legal form beyond “all operands are registers.” Study note: it still establishes these are not load-op or immediate variants.
