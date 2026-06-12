# Research: sources/llvm-project/mlir/test/lib/Dialect/LLVM/TestPatterns.cpp

## Purpose
Tests LLVM legalization pattern behavior, including direct replacement and optional pattern rollback.

## Important APIs/Data Structures
- `TestDirectReplacementOp` is an `OpRewritePattern` used for replacement behavior.
- `TestLLVMLegalizePatternsPass` exposes `allow-pattern-rollback`.
- The pass populates Arith, ControlFlow, and Func-to-LLVM conversion patterns.

## Control Flow
The pass configures an LLVM type converter and conversion target, adds conversion and test replacement patterns, then applies partial conversion. The rollback option influences dialect conversion behavior.

## Dependencies
- ArithToLLVM, ControlFlowToLLVM, FuncToLLVM, LLVM type converter, Func and LLVM dialects, Pass support, and dialect conversion.

## Integration Points
- Registered by `registerTestLLVMLegalizePatternsPass()`.
- Used by LLVM dialect tests to exercise conversion driver edge cases.

## Risks
- Pattern rollback changes observable failure/rewrite behavior; tests must pin the option.
- Direct replacement is synthetic and may not represent production conversion patterns.

## Test/Build Signals
Test signal is successful or intentionally failed legalization under the selected rollback mode.
