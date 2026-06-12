# Research: sources/llvm-project/mlir/test/mlir-translate/import-timing.ll

## Purpose
This small LLVM IR test verifies that `mlir-translate -import-llvm -mlir-timing` prints an execution time report for LLVM IR to MLIR translation.

## Important APIs/Data Structures
The source IR contains a single `define void @foo()` function that immediately returns. The important output is the timing report, not translated IR content.

## Control Flow
`mlir-translate` imports the LLVM IR and emits timing information to stderr/stdout. FileCheck verifies the report header, total execution time line, column name, and a timing entry named `Translate LLVMIR to MLIR`.

## Dependencies
The test depends on `mlir-translate`, LLVM IR import support, MLIR timing instrumentation, and FileCheck.

## Integration Points
This test protects command-line timing instrumentation for translation workflows. It ensures users and performance dashboards can see a named timing scope for LLVMIR import.

## Risks
The check is sensitive to timing report label text. Functional import behavior is minimally exercised because the IR module is intentionally trivial.

## Test/Build Signals
The run line is `mlir-translate %s -import-llvm -mlir-timing 2>&1 | FileCheck %s`. Passing means timing output is produced and contains the expected translation scope.
