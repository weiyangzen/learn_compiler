# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsISelDAGToDAG.cpp

Source group: `group-006534-5db26569cb3c`
Grouped report: `Docs/researches/groups/group-006534-5db26569cb3c_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsISelDAGToDAG.cpp`
- Purpose: supplies common DAG-to-DAG selection infrastructure for MIPS, including pass wiring, a few generic custom selections, and legacy pass wrapping.
- Important symbols/config: `runOnMachineFunction()` caches `Subtarget`, runs `SelectionDAGISel`, then calls subclass hook `processFunctionAfterISel`; `getGlobalBaseReg()` materializes the GOT base register from `MipsFunctionInfo`; `Select()` handles already-selected machine nodes, defers to subclass `trySelect`, folds `GLOBAL_OFFSET_TABLE`, and applies the vector optimization `selectVecAddAsVecSubIfProfitable()`.
- Dependencies/integration/risks: almost all address/splat complex-pattern selectors in this visible base file are `llvm_unreachable`, so the class is only safe when subclasses override or avoid those patterns. Additional integration points are `SelectInlineAsmMemoryOperand()` for `m`/`R`/`ZC` constraints, the unaligned-access assertion for loads/stores, and `isUnneededShiftMask()` using `KnownBits` to drop redundant shift masks.
