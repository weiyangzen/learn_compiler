# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsSEISelDAGToDAG.h

Source group: `group-006538-e953a2b77c8c`
Grouped report: `Docs/researches/groups/group-006538-e953a2b77c8c_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsSEISelDAGToDAG.h`
Declares the SE-specific DAG selector surface: address selectors, vector-splat matchers, custom node selectors, post-ISel processing, inline-asm memory constraint lowering, and profiling-call ABI emission. It is the map to the large `.cpp` implementation; for study, it clearly shows that SE selection extends the generic MIPS selector mostly through custom addressing and post-selection fixup hooks rather than wholesale replacement.
