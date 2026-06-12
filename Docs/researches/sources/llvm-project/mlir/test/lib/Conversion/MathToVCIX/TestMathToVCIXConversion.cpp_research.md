# Research: sources/llvm-project/mlir/test/lib/Conversion/MathToVCIX/TestMathToVCIXConversion.cpp

## Purpose
Defines the `test-math-to-vcix` FuncOp pass for testing conversion of selected scalar and vector `math` operations to the VCIX LLVM dialect. It gives tests a direct hook for cos, sin, tan, and log rewrites.

## Important APIs/Data Structures
- Pattern classes `MathCosToVCIX`, `MathSinToVCIX`, `MathTanToVCIX`, and `MathLogToVCIX` rewrite Math dialect ops.
- `TestMathToVCIX` is a `func::FuncOp` pass registered with `PassRegistration`.
- The file uses `arith`, `func`, `LLVM::VCIX`, `math`, and `vector` dialect APIs plus greedy pattern rewriting.

## Control Flow
The pass registers dependent dialects, populates a `RewritePatternSet` with the four math-to-VCIX patterns, and applies them greedily to the current function. Each pattern matches a math op and replaces it with the corresponding VCIX op using the original result type and operands.

## Dependencies
- Math IR for source ops, VCIX dialect for target ops, Vector and Arith dialects for test inputs, and GreedyPatternRewriteDriver.

## Integration Points
- Registered by `mlir::test::registerTestMathToVCIXPass()`.
- Built by the adjacent MathToVCIX CMake target into the MLIR test pass library.

## Risks
- Only four math functions are covered; tests should not assume broader MathToVCIX coverage.
- Greedy application hides ordering bugs if multiple patterns could match future ops with similar traits.

## Test/Build Signals
Primary test signal is the `test-math-to-vcix` pass changing math ops into VCIX dialect ops without conversion-target legality checks.
