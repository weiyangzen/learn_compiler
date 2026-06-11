# Research: sources/llvm-project/llvm/lib/Target/M68k/M68kISelDAGToDAG.cpp

Source group: `group-006525-de42f10981c8`
Grouped report: `Docs/researches/groups/group-006525-de42f10981c8_research.md`

## `sources/llvm-project/llvm/lib/Target/M68k/M68kISelDAGToDAG.cpp`
- Purpose: SelectionDAG instruction selector and address-mode matcher for M68k.
- Important symbols: `M68kISelAddressMode`, `isSafeStoreLoad`, `M68kDAGToDAGISel`, `matchAddress*`, `matchWrapper`, `SelectARI/ARID/ARII/AL/PCD/PCI`, `SelectInlineAsmMemoryOperand`.
- Dependencies: DAG ISel infrastructure, target machine/subtarget, M68k-specific ISD nodes and symbol flags.
- Integration role: converts legalized DAG into target nodes, especially complex memory addressing and PIC/GOT/PC-relative forms.
- Risks/study notes: several selectors are still unimplemented (`ARIPI`, `ARIPD`, load folding TODOs). Address matching has strict displacement-size assumptions and many context-dependent fallbacks, so it is a likely source of selection corner cases.
