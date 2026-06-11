# Research: sources/llvm-project/llvm/test/MC/AArch64/neon-scalar-by-elem-mul.s

Source group: `group-006753-1611c6cd49de`
Grouped report: `Docs/researches/groups/group-006753-1611c6cd49de_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/neon-scalar-by-elem-mul.s`
Purpose: validates scalar by-element `fmul` and `fmulx`. Important symbols are the mix of half/single/double sources and multiple lane indices; config requires `+fullfp16` for half cases. Integration role is extending by-element FP coverage beyond fused ops into plain and extended multiply; risk is no disassembler alias checks. Study note: compare `fmul` vs `fmulx` encodings to see how the “extended” semantic toggles a small opcode field while lane handling stays similar.
