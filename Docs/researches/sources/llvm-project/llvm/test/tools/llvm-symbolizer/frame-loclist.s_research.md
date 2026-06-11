# Research: sources/llvm-project/llvm/test/tools/llvm-symbolizer/frame-loclist.s

Source group: `group-007190-8eb03835dac4`
Grouped report: `Docs/researches/groups/group-007190-8eb03835dac4_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-symbolizer/frame-loclist.s`
Purpose: covers single-location expressions and `.debug_loc` location lists on AArch64, including stack slots, registers, and constant stack values. Important cases are `func00` with an edited `DW_OP_breg29` instead of `DW_OP_fbreg`, `func1`/`func2` with location-list transitions from stack to register, and `func3` where neither `b` nor `x` has a stack location so symbolizer should print unknown offsets. Dependencies are AArch64 object emission, `llvm-symbolizer FRAME`, and DWARF v4-style `.debug_loc`. Integration role is broad coverage of frame-location decoding; risk is that the assembly is hand-edited and tightly coupled to exact DWARF op semantics.
