# Research: sources/llvm-project/mlir/test/lib/Dialect/Math/TestPolynomialApproximation.cpp

## Purpose
Provides a test pass for lowering selected Math operations to polynomial approximations, optionally using AVX2-specific forms.

## Important APIs/Data Structures
- Option `enable-avx2` controls target-specific approximation paths.
- `populateMathPolynomialApproximationPatterns` fills the rewrite set.
- Uses X86 dialect when AVX2 paths are enabled.

## Control Flow
The pass creates a pattern set, populates polynomial approximation patterns with the AVX2 option, and applies them greedily.

## Dependencies
- Arith, Math, Vector, X86 dialects, Math transform passes, Pass support, and greedy rewrite driver.

## Integration Points
- Registered by `registerTestMathPolynomialApproximationPass()`.
- Built in the Math test pass target.

## Risks
- Approximation output is target-option-sensitive and may include X86 dialect operations.
- Numerical approximation details can shift when coefficients or lowering strategies change.

## Test/Build Signals
Test signal is replacement of Math ops by polynomial/vector/arith or AVX2-specific approximation IR.
