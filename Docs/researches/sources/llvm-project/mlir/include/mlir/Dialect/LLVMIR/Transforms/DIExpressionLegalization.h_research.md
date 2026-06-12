# Research: sources/llvm-project/mlir/include/mlir/Dialect/LLVMIR/Transforms/DIExpressionLegalization.h

## Purpose
Declares known pre-export legalization patterns for LLVM dialect `DIExpressionAttr` values.

## Important APIs/data structures
- `MergeFragments` derives from `DIExpressionRewriter::ExprRewritePattern`.
- `MergeFragments::match` identifies adjacent `DW_OP_LLVM_fragment` operators that can be combined.
- `MergeFragments::replace` emits the replacement operator list.
- `legalizeDIExpressionsRecursively(Operation *op)` registers known patterns and applies them to all operations under `op`.

## Control flow
The runner traverses an operation tree and rewrites debug expressions. The declared pattern matches a contiguous operator range, then replaces adjacent fragments like `(32,32), (32,64)` with a single merged fragment `(64,32)`.

## Dependencies
Includes `DIExpressionRewriter.h` and depends on the LLVM dialect debug-info attribute model. Uses `Operation` through the declaration of the recursive legalization function.

## Integration points
This header is used by export-preparation code before translating MLIR LLVM dialect debug expressions to LLVM IR. It builds on the generic rewriter declared in the companion header.

## Risks
Debug-expression rewriting must preserve DWARF semantics; merging fragments with incorrect offsets or sizes would corrupt variable location metadata. Recursive application over all ops also means patterns must be stable and terminate.

## Test/build signals
Build coverage requires compiling the declarations with `DIExpressionRewriter`. Tests should construct LLVM dialect debug expressions with adjacent and non-adjacent fragments and verify the recursive legalizer's output before LLVM export.
