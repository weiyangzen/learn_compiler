# Research: sources/llvm-project/mlir/test/lib/Analysis/TestAliasAnalysis.cpp

## Purpose

Provides test passes for MLIR alias analysis, mod/ref analysis, and extension of local alias analysis with a synthetic restrict argument rule.

## Important APIs and Data Structures

Defines printer helpers, `TestAliasAnalysisPass`, `TestAliasAnalysisModRefPass`, `LocalAliasAnalysisRestrict`, and `TestAliasAnalysisExtendingPass`. It uses `AliasAnalysis`, `LocalAliasAnalysis`, `AliasResult`, `ModRefResult`, and `FunctionOpInterface`.

## Control Flow

The base helpers collect results and region block arguments from operations marked with `test.ptr`, then query all value pairs or all operation/location mod-ref pairs. The extending pass constructs a local `AliasAnalysis`, adds `LocalAliasAnalysisRestrict`, and reruns the same pairwise queries.

## Dependencies

Depends on MLIR alias analysis infrastructure, local alias analysis, function interfaces, pass registration, and test attributes `test.ptr` plus `local_alias_analysis.restrict`.

## Integration Points

Registered in `MLIRTestAnalysis` as `test-alias-analysis`, `test-alias-analysis-modref`, and `test-alias-analysis-extending` for FileCheck-based MLIR analysis tests.

## Risks

The output format is test-facing and order-sensitive. The restrict extension must only apply to function arguments and must preserve `MustAlias` for identical values before applying `NoAlias` shortcuts.

## Test and Build Signals

Builds in `MLIRTestAnalysis`; runtime signal is deterministic stderr output showing alias and mod/ref answers for marked test IR.
