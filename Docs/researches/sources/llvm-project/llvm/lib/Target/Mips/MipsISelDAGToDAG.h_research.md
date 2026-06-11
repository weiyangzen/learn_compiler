# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsISelDAGToDAG.h

Source group: `group-006534-5db26569cb3c`
Grouped report: `Docs/researches/groups/group-006534-5db26569cb3c_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsISelDAGToDAG.h`
- Purpose: declares the abstract base selector API used by MIPS DAG isel implementations and exposes the generated matcher include boundary.
- Important symbols/config: `MipsDAGToDAGISel` derives from `SelectionDAGISel`, owns `Subtarget`, includes `MipsGenDAGISel.inc`, declares many virtual complex-pattern helpers (`selectAddr*`, `selectVSplat*`), and requires subclasses to implement `trySelect()` plus `processFunctionAfterISel()`. `MipsDAGToDAGISelLegacy` wraps it for legacy pass-manager use.
- Dependencies/integration/risks: this header defines the contract that concrete MIPS selectors must satisfy; the many virtual selectors match the patterns referenced from TableGen-generated code. Study note: because the base `.cpp` implementations mostly abort, these declarations are not optional extension points in practice; they are part of the correctness boundary for any concrete MIPS selector class.
