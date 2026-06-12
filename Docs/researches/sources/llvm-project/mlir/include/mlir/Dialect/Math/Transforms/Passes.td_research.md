# Research: sources/llvm-project/mlir/include/mlir/Dialect/Math/Transforms/Passes.td

## Purpose
This TableGen file defines transform passes for the Math dialect.

## Important APIs/data structures
Declared passes are `MathUpliftToFMA`, `MathExtendToSupportedTypes`, `MathExpandOpsPass`, and `MathSincosFusionPass`. Options include `extra-types` and `target-type` for low-precision legalization, and `ops` for selecting expansion mnemonics.

## Control flow
The passes are declarative records that generate pass declarations and registration. `math-uplift-to-fma` rewrites eligible arith add/mul sequences. `math-extend-to-supported-types` inserts `arith.extf` and `arith.truncf` around unsupported math functions. `math-expand-ops` expands selected math ops into more fundamental operations. `math-sincos-fusion` fuses sin and cos operations.

## Dependencies
The file includes `PassBase.td`. Declared dependent dialects include Math and Arith depending on the pass.

## Integration points
These pass definitions feed `Passes.h.inc`, C API generation, and pass docs. They are used by lowering pipelines preparing Math ops for target-supported operations.

## Risks
Fast-math legality is central to FMA uplift. Extend-to-supported-types intentionally excludes `math.fma`, so pipelines must handle low-precision FMA separately if needed. The `ops` option relies on exact operation mnemonics.

## Test/build signals
TableGen generation validates syntax. Functional tests should cover each pass, option parsing, dependent dialect loading, selective expansion, low-precision type extension/truncation, and sin/cos fusion opportunities.
