# Research: sources/llvm-project/mlir/lib/Dialect/LLVMIR/Transforms/LegalizeForExport.cpp

## Purpose
This file implements LLVM dialect export legalization. It prepares control flow and debug expressions so MLIR LLVM dialect operations translate cleanly to LLVM IR.

## Important APIs/data structures
The key utility is `mlir::LLVM::ensureDistinctSuccessors(Operation *)`, backed by a block-local `ensureDistinctSuccessors(Block &)`. The pass class is `LegalizeForExportPass`, generated from `LLVMLegalizeForExportPassBase`. It also invokes `LLVM::legalizeDIExpressionsRecursively`.

## Control Flow
For each block terminator, the helper groups successor positions by target block, ignoring successors with no block arguments. Starting from the second occurrence of any repeated successor with arguments, it creates a dummy block in the same region, retargets that successor edge to the dummy block, mirrors the original successor argument types on the dummy block, and branches onward to the original successor. The pass walks nested regions with early-increment safety, performs this successor legalization, then legalizes DI expressions recursively.

## Dependencies
The file depends on the LLVM dialect for `LLVM::BrOp`, debug expression legalization, MLIR block and builder APIs, generated pass declarations, and pass infrastructure.

## Integration Points
LLVM IR PHI construction cannot represent one predecessor branching multiple times to the same successor with different arguments as separate predecessor edges. This pass normalizes such CFG shapes before LLVM IR export. It also centralizes debug expression legalization for export clients.

## Risks
Dummy block insertion changes CFG shape and can affect analyses if run at the wrong point. The new dummy blocks receive arguments and branch with those same arguments, relying on dominance from the original block for values. Repeated successors without arguments are intentionally skipped. Pass users must ensure later canonicalization or translation handles the extra blocks.

## Test/build signals
Tests should cover repeated successors with different arguments, repeated successors without arguments, non-terminator or empty blocks, nested regions, and DI expression legalization in the same pass. Build coverage comes through `MLIRLLVMIRTransforms`.
