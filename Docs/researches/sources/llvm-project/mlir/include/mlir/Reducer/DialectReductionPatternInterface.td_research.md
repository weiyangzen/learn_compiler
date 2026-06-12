# Research: sources/llvm-project/mlir/include/mlir/Reducer/DialectReductionPatternInterface.td

## Purpose
This TableGen file defines the dialect interface used by mlir-reduce to collect reduction rewrite patterns from dialects.

## Important APIs/Data Structures
`DialectReductionPatternInterface` is a `DialectInterface` in namespace `::mlir`. It declares pure virtual `populateReductionPatterns(RewritePatternSet &patterns)` and optional `populateReductionPatternsWithTester(RewritePatternSet &patterns, Tester &tester)`.

## Control Flow
A dialect implements the generated interface and contributes reduction patterns to a `RewritePatternSet`. Reduction passes query loaded dialects for this interface, populate pattern sets, and apply patterns while generating reduced variants. The tester-aware hook allows patterns to make interestingness-guided choices.

## Dependencies
It includes `mlir/IR/Interfaces.td` and references C++ types `mlir::RewritePatternSet` and `mlir::Tester`.

## Integration Points
The generated declarations are included by `ReductionPatternInterface.h`. Dialects can delegate DRR-generated pattern population to `populateWithGenerated(patterns)` when generated patterns have the same signature.

## Risks
Reduction patterns must simplify IR while preserving the interesting behavior under test. Tester-aware patterns must avoid excessive tester invocations because each check may run an external program. Implementations must ensure required reducer headers are visible where the generated interface is included.

## Test/Build Signals
Build signals include successful generation of `DialectReductionPatternInterface.h.inc`. Functional tests should load a dialect implementing the interface, populate patterns, and verify that mlir-reduce applies both normal and tester-aware reduction hooks.
