# Research: sources/llvm-project/polly/include/polly/CodeGen/Utils.h

## Purpose
Declares code-generation utility support for conditionally executing optimized SCoP code while preserving the original code path.

## Important APIs/data structures
Defines `BBPair` as a pair of `llvm::BasicBlock *` and declares `executeScopConditionally(Scop &, llvm::Value *RTC, llvm::DominatorTree &, llvm::RegionInfo &, llvm::LoopInfo &)`, returning a pair of generated block range and conditional branch instruction.

## Control flow
The documented transformation splits control flow before the original SCoP, branches on the runtime condition to either original or new SCoP code, and joins both paths after the region.

## Dependencies
Depends on LLVM `Value`, `BasicBlock`, `DominatorTree`, `RegionInfo`, `LoopInfo`, and `CondBrInst`, plus Polly `Scop`.

## Integration points
Used by top-level Polly code generation when runtime checks guard optimized code, allowing fallback to original code if assumptions fail.

## Risks
CFG surgery must update dominator, region, and loop analyses consistently. Incorrect join/split block construction can break SSA or region structure.

## Test/build signals
Validated by Polly runtime-check codegen tests and LLVM verifier success after conditional SCoP insertion.
