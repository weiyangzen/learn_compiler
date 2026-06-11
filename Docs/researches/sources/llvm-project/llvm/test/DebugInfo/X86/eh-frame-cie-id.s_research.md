# Research: sources/llvm-project/llvm/test/DebugInfo/X86/eh-frame-cie-id.s

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/eh-frame-cie-id.s`
Purpose: regression for `.eh_frame` FDE parsing where CIE pointer `0xffffffff` must not be mistaken for a `.debug_frame`-style CIE ID. The file contains only one FDE-like record and expects `missing CIE`. Dependency is `llvm-dwarfdump -debug-frame` handling of `.eh_frame`’s distinct semantics. Study note: `.eh_frame` and `.debug_frame` are similar enough that accidental code sharing bugs are plausible.
