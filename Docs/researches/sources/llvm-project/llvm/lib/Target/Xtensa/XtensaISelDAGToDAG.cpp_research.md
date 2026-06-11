# Research: sources/llvm-project/llvm/lib/Target/Xtensa/XtensaISelDAGToDAG.cpp

Source group: `group-006638-de478572a993`
Grouped report: `Docs/researches/groups/group-006638-de478572a993_research.md`

## `sources/llvm-project/llvm/lib/Target/Xtensa/XtensaISelDAGToDAG.cpp`
- Purpose: DAG-to-DAG selector with custom address-mode matching and a few manual opcode selections around shifts and funnel-shift-like operations.
- Important symbols: `XtensaDAGToDAGISel`, `selectMemRegAddr`, `selectMemRegAddrISH1/2/4`, `Select`, `SelectInlineAsmMemoryOperand`. Uses generated matcher `XtensaGenDAGISel.inc`.
- Dependencies: `SelectionDAGISel`, `XtensaSubtarget`, target opcodes `SSL/SSR/SLL/SRL/SRA/SRC/EXTUI`, and helper `Xtensa::isValidAddrOffset`.
- Integration role: turns legalized DAG nodes into concrete machine nodes when patterns alone are insufficient, especially variable shifts and base+offset memory addressing.
- Risks: PIC is only diagnosed, not supported; target external/global addresses are rejected by memory selector; `SRL` constant handling prefers `EXTUI` for shifts outside 0..15, so correctness depends on that transform.
- Study notes: the memory selector is simple: FI, base+const if offset encodes, else base with zero offset. That constraint feeds almost all load/store patterns.
