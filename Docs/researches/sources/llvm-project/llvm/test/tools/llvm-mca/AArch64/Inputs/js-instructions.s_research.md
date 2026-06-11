# Research: sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Inputs/js-instructions.s

Source group: `group-007032-d82ae04ebd5e`
Grouped report: `Docs/researches/groups/group-007032-d82ae04ebd5e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/AArch64/Inputs/js-instructions.s`
This single-instruction file exists to cover `fjcvtzs`, the JavaScript conversion instruction. Its role is pure feature/decoder smoke testing: if the target lacks support, the failure is obvious and localized. The tradeoff is obvious too: there is no operand-shape or performance breadth beyond one canonical form.
