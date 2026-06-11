# Research: sources/llvm-project/llvm/lib/Target/RISCV/GISel/RISCVInstructionSelector.cpp

Source group: `group-006560-2d8baafa936b`
Grouped report: `Docs/researches/groups/group-006560-2d8baafa936b_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/GISel/RISCVInstructionSelector.cpp`
- Purpose: GlobalISel instruction selector for RISC-V. It bridges legalized generic MIR (`G_*`) to concrete RISC-V opcodes/pseudos, mixing TableGen-generated matching (`RISCVGenGlobalISel.inc`) with a substantial set of custom C++ selectors.
- Important symbols: `RISCVInstructionSelector`, `select`, `preISelLower`, `materializeImm`, `selectAddr`, `selectIntrinsic*`, `selectExtractSubvector`, `selectInsertSubVector`, `emitFence`, and many `ComplexRendererFns` helpers used by TableGen patterns. `MaxRecursionDepth` limits recursive user analysis in `hasAllNBitUsers`.
- Dependencies: tightly coupled to `RISCVSubtarget`, `RISCVInstrInfo`, `RISCVRegisterInfo`, `RISCVRegisterBankInfo`, `RISCVMatInt`, `GISelValueTracking`, and generated GlobalISel tables. Vector lowering depends on RVV pseudo lookup helpers such as `getVLEPseudo`, `getVLXPseudo`, `getVSXPseudo`.
- Integration role: runs after legalizer/combiner phases to finalize MIR into target opcodes. It also performs late canonicalizations that SelectionDAG historically handled, such as immediate materialization, branch compare folding, address materialization by code model/PIC mode, fence emission, and lowering RVV intrinsics to pseudos recognized later by vsetvli insertion / expansion passes.
- Risks: this file carries a lot of target semantics in ad hoc logic. Notable risk areas are recursion-sensitive demanded-bits reasoning, RV32/RV64 split behavior, code-model-specific address lowering, pointer-to-int rewrites in `preISelLower`, and manual vector intrinsic operand indexing (`CurOp`) which is easy to break when intrinsic signatures evolve.
- Study notes: the most consequential paths are `select`, `selectAddr`, `materializeImm`, and the RVV intrinsic cases. The custom renderers and match helpers show which pre-isel patterns TableGen expects. The `selectLoad/Store` path is also important because it decides between Zalasr atomics, regular reg+imm forms, and address folding.
