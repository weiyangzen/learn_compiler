# Research: sources/llvm-project/mlir/test/lib/Analysis/TestAliasAnalysis.h

## Purpose

Declares shared base classes and printer APIs for MLIR alias-analysis test passes.

## Important APIs and Data Structures

Defines `TestAliasAnalysisBase`, `TestAliasAnalysisModRefBase`, `printAliasResult`, and `printModRefResult` using `AliasAnalysis`, `AliasResult`, and `ModRefResult`.

## Control Flow

Concrete passes inherit the base classes and call `runAliasAnalysisOnOperation`; the header separates common declarations from implementation in `TestAliasAnalysis.cpp`.

## Dependencies

Depends on `mlir/Analysis/AliasAnalysis.h` and MLIR operation/value types.

## Integration Points

Included by `TestAliasAnalysis.cpp`; enables multiple test passes to share output formatting and collection logic.

## Risks

Signature changes here must stay synchronized with the implementation. Because it is test infrastructure, formatting API drift breaks FileCheck users.

## Test and Build Signals

Build signal is successful compilation of `MLIRTestAnalysis`; runtime signals come from the alias-analysis passes.
