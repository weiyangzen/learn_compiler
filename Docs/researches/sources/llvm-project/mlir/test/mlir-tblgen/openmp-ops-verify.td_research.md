# Research: sources/llvm-project/mlir/test/mlir-tblgen/openmp-ops-verify.td

## Purpose
This file verifies diagnostics produced by `-verify-openmp-ops` when clause-based OpenMP operation definitions override or omit fields supplied by their clauses.

## Important APIs/Data Structures
It defines `OpenMP_SimpleClause`, `OpenMP_IndirectClauseSkip`, `IndirectClause`, `MultiSuperClassClause`, and several `OpenMP_Op` records that intentionally override `arguments`, `assemblyFormat`, `description`, or `extraClassDeclaration`. The skip flags on `OpenMP_Clause` control whether missing clause-provided fields should be diagnosed.

## Control Flow
The run line builds `OmpCommon.td`, then executes `not mlir-tblgen -verify-openmp-ops`. The verifier inspects each operation's clause list and compares clause-provided arguments, required assembly fragments, descriptions, and extra declarations against the operation fields. FileCheck expects warnings for recoverable omissions and an error for missing clause description propagation.

## Dependencies
The file includes `mlir/Dialect/OpenMP/OpenMPOpBase.td` and depends on generated OpenMP directive declarations from LLVM's `OMP.td`. It uses TableGen inheritance and multiple-superclass records to verify clause discovery through inheritance.

## Integration Points
This test protects OpenMP dialect authoring rules for clause composition. It ensures operation definitions either include clause-provided pieces or explicitly skip them, preventing silently incomplete generated ops or documentation.

## Risks
Diagnostics are wording-sensitive and distinguish warnings from errors. The test also relies on numeric prefixes in def names to keep reporting order stable.

## Test/Build Signals
Passing requires the `not mlir-tblgen -verify-openmp-ops` command to fail for the expected error while emitting all checked warnings and no diagnostics for skip-flag cases.
