# Research: sources/llvm-project/llvm/test/MC/LoongArch/Macros/macros-li-bad.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/Macros/macros-li-bad.s`
Purpose: negative tests for `li.w`/`li.d` immediate width checking. It distinguishes 32-bit immediate overflow, 64-bit immediate overflow/parse failure, and rejection of symbolic non-constant operands. Role: ensures the macro front-end refuses expressions that the constant materializer is not designed to lower. Study note: the difference between `unknown operand` and width-specific errors is intentional parser behavior.
