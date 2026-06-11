# Research: sources/llvm-project/llvm/lib/Target/Sparc/SparcISelDAGToDAG.cpp

Source group: `group-006586-a156cefe5a27`
Grouped report: `Docs/researches/groups/group-006586-a156cefe5a27_research.md`

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcISelDAGToDAG.cpp`
- Purpose: SelectionDAG-to-DAG instruction selector for SPARC, including address-mode selection, inline-asm operand repair, and custom division/global-base handling.
- Important symbols: `SparcDAGToDAGISel`, `SelectADDRrr`, `SelectADDRri`, `SelectInlineAsmMemoryOperand`, `tryInlineAsm`, `getGlobalBaseReg`, `Select`.
- Dependencies/integration: uses generated `SparcGenDAGISel.inc`, `SparcSelectionDAGInfo`, `SparcTargetMachine`, `SparcSubtarget`, and SelectionDAG infrastructure.
- Risks: `tryInlineAsm` is intentionally described as a hack copied from ARM and is brittle; it rewrites paired i64 asm operands into `IntPair` registers using glue-sensitive DAG surgery. Custom divide selection manually writes `%y` and only handles non-immediate 32-bit divides in this path.
- Study notes: address selection prefers `reg+imm13`, recognizes `SPISD::Lo` patterns, and rejects direct-call-like target nodes from normal memory-form matching. This file is the main bridge from legalized generic DAG nodes into SPARC-specific machine patterns.
