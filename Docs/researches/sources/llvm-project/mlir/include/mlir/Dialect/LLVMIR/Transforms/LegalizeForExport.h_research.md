# Research: sources/llvm-project/mlir/include/mlir/Dialect/LLVMIR/Transforms/LegalizeForExport.h

## Purpose
Declares APIs for preparing LLVM dialect IR so it can be translated to LLVM IR.

## Important APIs/data structures
- Uses `GEN_PASS_DECL_LLVMLEGALIZEFOREXPORTPASS` to include the generated pass declaration.
- `ensureDistinctSuccessors(Operation *op)` rewrites control flow so argument-taking successor edges are distinct for LLVM PHI semantics.
- Forward declares `Operation` and `Pass`.

## Control flow
The pass declaration exposes a full legalization pass. The standalone helper walks operations and inserts dummy blocks where a predecessor branches to the same successor multiple times with different block arguments, allowing LLVM PHI nodes to distinguish incoming values by predecessor block.

## Dependencies
Depends on generated pass declarations from `Passes.h.inc` and standard `<memory>`. The helper uses MLIR operation/control-flow infrastructure through implementation code outside this header.

## Integration points
Included by the aggregate LLVM transform `Passes.h`. It is part of the export path from MLIR LLVM dialect to LLVM IR, especially for region control flow that maps to LLVM basic blocks and PHI nodes.

## Risks
Incorrect successor splitting can alter CFG structure, block argument mapping, or dominance. The helper exists because LLVM IR cannot represent multiple incoming PHI values from the same predecessor, so missing this legalization can produce invalid or ambiguous LLVM IR.

## Test/build signals
Build signal is generated pass declaration availability. Tests should include blocks with duplicate successors carrying different values and verify legal CFG/PHI translation after legalization.
