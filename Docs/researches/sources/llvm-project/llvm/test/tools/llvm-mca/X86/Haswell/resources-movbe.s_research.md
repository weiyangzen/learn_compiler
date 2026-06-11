# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Haswell/resources-movbe.s

Source group: `group-007114-c26b1298abf6`
Grouped report: `Docs/researches/groups/group-007114-c26b1298abf6_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Haswell/resources-movbe.s`
Purpose: checks `movbe` load and store forms for 16/32/64-bit operands. Important symbols are the endian-swapping store/load variants and checks showing stores as `3` uOps with `MayStore`, while loads are `2` uOps with `MayLoad`. Dependencies are `llvm-mca`, FileCheck, and Haswell’s scheduling entry for byte-swap moves. Risks: this only validates simple `[rax]` addressing and does not distinguish alignment or cache behavior. Study notes: store forms spread work across address, data, and execution ports; load forms are cheaper in uOps but still higher latency than plain moves because of the byte-swap work.
