# Research: sources/llvm-project/mlir/test/lib/Dialect/Linalg/TestLinalgElementwiseFusion.cpp

## Purpose
Defines a multi-mode test pass for Linalg elementwise fusion, reshape folding by expansion/collapse, multi-use producer fusion, and dimension collapse.

## Important APIs/Data Structures
- Options include `fuse-generic-ops`, control variants, reshape expansion/collapse modes, `fuse-multi-use-producer`, and `collapse-dimensions`.
- `TestMultiUseProducerFusion` is a custom `OpRewritePattern<linalg::GenericOp>`.
- Uses `populateElementwiseOpsFusionPatterns`, reshape folding pattern population APIs, `fuseElementwiseOps`, and `populateCollapseDimensions`.

## Control Flow
The pass selects a pattern set based on options, optionally configures control functions limiting fused operands, and applies patterns greedily. Multi-use producer testing uses a custom pattern to explicitly try producer fusion.

## Dependencies
- Affine IR, Func IR, Linalg transforms, PassManager, GreedyPatternRewriteDriver, and LLVM TypeSwitch/SetVector utilities.

## Integration Points
- Registered by `registerTestLinalgElementwiseFusion()`.
- Used by Linalg lit tests that need fine-grained fusion mode selection.

## Risks
- Many options share one pass; incompatible option combinations can make expected output unclear.
- Control functions intentionally block some fusions, so tests must reflect selected mode.

## Test/Build Signals
Test signal is fused Linalg elementwise IR, folded reshape patterns, or intentionally blocked fusion depending on flags.
