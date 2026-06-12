# Research: sources/llvm-project/mlir/include/mlir/Dialect/Vector/Transforms/LoweringPatterns.h

## Purpose
`LoweringPatterns.h` declares pattern-population entry points for progressively lowering Vector dialect operations into simpler vector operations, arith/scf/memref operations, or LLVM matrix/vector intrinsics.

## Important APIs/Data Structures
The main APIs are `populateVectorContractLoweringPatterns`, `populateVectorOuterProductLoweringPatterns`, multi-reduction reorder/flatten/unroll population functions, broadcast/mask/shape-cast/transpose/transfer/scan/step/gather/interleave/bitcast/shuffle lowerings, masked-load/store emulation, vector-mask lowering for side-effecting ops, rank-reducing FMA, to/from-elements-to-shuffle-tree, and special high-benefit registrations for `vector.contract` to `llvm.intr.matrix.multiply` and `vector.transpose` to `llvm.intr.matrix.flat_transpose`.

The functions accept `RewritePatternSet &`, strategy enums such as `VectorContractLowering`, `VectorMultiReductionLowering`, and `VectorTransposeLowering`, optional ranks/benefits, and other pattern-specific controls.

## Control Flow
Callers create a `RewritePatternSet`, invoke one or more populate functions, and apply the patterns through MLIR's rewrite infrastructure. Many lowerings are progressive: high-rank or compound vector ops are rewritten into lower-rank ops, extracts/inserts, transposes, broadcasts, `scf.if`, loads/stores, or LLVM-compatible forms.

## Dependencies
The header includes `VectorRewritePatterns.h` and `VectorTransforms.h`, which provide strategy enums and common pattern infrastructure. It uses MLIR's `RewritePatternSet`, `PatternBenefit`, and `std::optional`.

## Integration Points
Vector transform ops, conversion passes, and pass pipelines call these functions to configure exactly which lowerings run. `VectorTransformOps.td` descriptor ops correspond closely to many of these population functions.

## Risks
Several lowerings are phase-sensitive: some are intended after bufferization, some are performance-sensitive fallback paths, and some rely on target support such as LLVM matrix intrinsics. Pattern benefit choices can change which lowering wins when multiple patterns match.

## Test/Build Signals
Compilation verifies that declared functions match implementations. MLIR rewrite tests should cover each population entry point's expected IR rewrites, including strategy-specific multi-reduction/contraction/transpose behavior.
