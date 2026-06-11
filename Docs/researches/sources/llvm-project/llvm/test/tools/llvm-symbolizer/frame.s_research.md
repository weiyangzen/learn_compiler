# Research: sources/llvm-project/llvm/test/tools/llvm-symbolizer/frame.s

Source group: `group-007190-8eb03835dac4`
Grouped report: `Docs/researches/groups/group-007190-8eb03835dac4_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-symbolizer/frame.s`
Purpose: exercises frame reconstruction through inlined AArch64 HWASan-instrumented code with lexical blocks and tagged stack locals. Important symbols are abstract inline functions `h` and `g`, concrete function `f`, locals `a/b/c/d`, `DW_AT_LLVM_tag_offset`, multiple `DW_TAG_inlined_subroutine` DIEs, `.debug_ranges`, and `.debug_loc` entries for inlined parameters. Dependencies are AArch64 codegen conventions, HWASan-style tagged pointers, and symbolizer support for inline stacks plus frame variables. Integration role is high-complexity coverage for mixed inlining and stack tagging; risk is that the test is brittle because many address/range relationships must stay internally consistent.
