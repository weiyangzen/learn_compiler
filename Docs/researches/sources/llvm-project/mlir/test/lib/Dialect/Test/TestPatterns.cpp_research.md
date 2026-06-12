# Research: sources/llvm-project/mlir/test/lib/Dialect/Test/TestPatterns.cpp

## Purpose
This file registers a suite of MLIR Test dialect passes that exercise pattern rewriting, greedy and walk drivers, dialect conversion, return type inference, derived attributes, dynamic ops, remapped values, block merging, selective replacement, and fold helpers.

## Important APIs/Data Structures
Key APIs are `RewritePattern`, `OpRewritePattern`, `ConversionPattern`, `ConversionPatternRewriter`, `RewritePatternSet`, `ConversionTarget`, `TypeConverter`, `GreedyRewriteConfig`, `ConversionConfig`, and `PassRegistration`. Important pass classes include `TestGreedyPatternDriver`, `TestStrictPatternDriver`, `TestWalkPatternDriver`, `TestLegalizePatternDriver`, `TestTypeConversionDriver`, and `TestMergeBlocksPatternDriver`.

## Control Flow
Helper native-code-call functions feed generated patterns from `TestPatterns.inc`. Each pass constructs patterns and targets, configures driver options, runs a rewrite or conversion driver, and optionally emits remarks or function/module attributes to expose results to FileCheck tests.

## Dependencies
The file depends on Test dialect generated ops/types plus Arith, Func, Tensor, SCF, ControlFlow structural conversions, fold utilities, greedy/walk rewrite drivers, and dialect conversion infrastructure.

## Integration Points
`registerPatternsTestPass()` registers all test passes for test tools. `populateTestReductionPatterns()` exposes generated reduction patterns to other Test dialect test support code.

## Risks
Many patterns intentionally create illegal IR, trigger rollback, erase blocks, or use dynamic/unregistered operations. Changes to conversion legality, rewriter notifications, materialization, or recursion behavior can break these tests even if production dialects still work.

## Test and Build Signals
Successful build requires generated `TestPatterns.inc` and Test op declarations. Runtime signal is mainly `mlir-opt` lit coverage using pass arguments such as `test-greedy-patterns`, `test-legalize-patterns`, `test-legalize-type-conversion`, and `test-fold-type-converting-op`.
