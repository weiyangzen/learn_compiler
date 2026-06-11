# Research: sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXImageOptimizer.cpp

Source group: `group-006542-51305c61c7c3`
Grouped report: `Docs/researches/groups/group-006542-51305c61c7c3_research.md`

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXImageOptimizer.cpp`
- Purpose: defines `NVPTXImageOptimizer`, a `FunctionPass` that performs a narrow IR optimization for NVPTX image/sampler/surface type checks by folding `nvvm_istypep_*` intrinsics when the opaque image type is already knowable.
- Important symbols: `runOnFunction`, `replaceIsTypeP`, `cleanupValue`, and `replaceWith`. `InstrToDelete` batches removals after traversal. `createNVPTXImageOptimizerPass()` exposes pass construction.
- Dependencies: uses `NVPTX.h`, `NVVMProperties.h`, LLVM intrinsics headers including `IntrinsicsNVPTX.h`, and IR instruction classes. The optimization hinges on `getPTXOpaqueType(...)` and `PTXOpaqueType` enum values.
- Integration role: this pass runs at IR level before codegen, simplifying NVVM image-access control flow and making later CFG cleanup and dead code elimination easier. It only touches recognized NVVM intrinsics for sampler/surface/texture queries.
- Risks: `replaceWith` implements ad hoc DCE by rewriting conditional branches to unconditional ones and queuing the old branches for deletion; it only special-cases `CondBrInst` users and assumes branch successor ordering matches the boolean constant. `cleanupValue` only strips `ExtractValueInst`, so other wrappers around the operand prevent folding. If `getPTXOpaqueType` returns `None`, the pass intentionally leaves code unchanged.
- Study notes: this file is small but useful for understanding how NVPTX leverages NVVM metadata/type knowledge above SelectionDAG. The pass is conservative and local; it does not attempt general constant propagation beyond known opaque image types.
