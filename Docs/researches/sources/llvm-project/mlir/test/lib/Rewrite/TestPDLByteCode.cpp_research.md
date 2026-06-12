# Research: sources/llvm-project/mlir/test/lib/Rewrite/TestPDLByteCode.cpp

## Purpose
Tests PDL bytecode pattern execution, custom constraints, custom creators, and custom rewrite callbacks.

## Important APIs/Data Structures
Defines `TestPDLByteCodePass`, several `registerConstraintFunction` callbacks over `PatternRewriter`, `PDLResultList`, and `PDLValue`, plus rewrite creators returning operations, types, strings, and variadic value/type ranges.
Local definitions observed: `TestPDLByteCodePass`.

## Control Flow
`runOnOperation` finds nested `patterns` and `ir` modules, removes the pattern module from the IR, wraps it in `PDLPatternModule`, registers native hooks, adds it to a `RewritePatternSet`, and applies patterns greedily to the IR module body region.

## Dependencies
Depends on PDL interpreter dialect support, pass infrastructure, `PDLPatternModule`, and greedy pattern rewriting.
Includes/imports observed: `mlir/Dialect/PDLInterp/IR/PDLInterp.h`; `mlir/Pass/Pass.h`; `mlir/Pass/PassManager.h`; `mlir/Transforms/GreedyPatternRewriteDriver.h`.

## Integration Points
Registered as `test-pdl-bytecode-pass` and built only when PDL-in-pattern-match support is enabled by the rewrite test CMake file.

## Risks
Tests rely on exact symbol names `patterns` and `ir` and exact operation names such as `test.success_op`; missing modules cause a silent no-op.

## Test/Build Signals
Build signals come from `MLIRTestRewrite`; runtime signals are FileCheck-based MLIR tests that observe rewrites or failures from registered bytecode hooks.

Source length: 198 lines.
