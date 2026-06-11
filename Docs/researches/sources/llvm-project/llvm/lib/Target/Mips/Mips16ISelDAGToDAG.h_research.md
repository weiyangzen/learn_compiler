# Research: sources/llvm-project/llvm/lib/Target/Mips/Mips16ISelDAGToDAG.h

Source group: `group-006531-7dfbfbd74aa5`
Grouped report: `Docs/researches/groups/group-006531-7dfbfbd74aa5_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/Mips16ISelDAGToDAG.h`
- Purpose: declaration of the Mips16 DAG selector and its legacy wrapper.
- Important symbols/configuration: methods for custom multiply selection, address selection, post-isel processing, and global-base-register initialization.
- Dependencies: inherits from `MipsDAGToDAGISel`.
- Integration role: interface point between target machine setup and the Mips16-specific selector implementation.
- Risks: visible declaration `initMips16SPAliasReg` has no implementation in the provided source, so it is either defined elsewhere or dead API surface.
- Study notes: use this as the index for where Mips16 diverges from base MIPS instruction selection.
