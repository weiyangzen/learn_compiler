# Research: sources/llvm-project/mlir/lib/Tools/mlir-tblgen/MlirTblgenMain.cpp

## Purpose
This file implements the main driver routine for `mlir-tblgen`. It selects an MLIR TableGen generator, optionally warns or errors on deprecated ODS definitions, and delegates parsing/output management to LLVM TableGen.

## Important APIs/data structures
`mlir::MlirTblgenMain` is the exported entry point. `DeprecatedAction` controls `-on-deprecated` behavior. `findUse` recursively searches TableGen `Init` graphs for uses of a deprecated def with memoization. `warnOfDeprecatedUses` scans `RecordKeeper` definitions for `odsDeprecated`. `generator` stores the selected `GenInfo` from `GenNameParser`.

## Control Flow
Command-line parsing initializes `-on-deprecated` and the generator parser. `TableGenMain` invokes a lambda that captures generated output into a string. `mlirTableGenMain` first emits deprecation warnings or fatal errors if requested, then either prints the raw records when no generator is selected or invokes the selected generator.

## Dependencies
It depends on MLIR TableGen generator metadata/parsing, LLVM command-line and InitLLVM support, signal handling, TableGen records, diagnostics, and `TableGenMain`.

## Integration Points
The file is packaged by `MLIRTblgenLib`. Generator implementations register `GenInfo` elsewhere; this driver discovers them through `GenNameParser`. ODS deprecation detection is MLIR-specific policy layered on top of LLVM TableGen records.

## Risks
Deprecation scanning intentionally recurses into anonymous defs but not named defs to avoid duplicate warnings; changes in TableGen record shape could affect warning precision. `actionOnDeprecatedValue` and `generator` are static globals, so tests in a reused process must avoid conflicting option registrations. Fatal deprecation mode aborts after warnings are found.

## Test/build signals
Tests should cover generator selection, raw-record printing with no generator, deprecation `none/warn/error` modes, anonymous nested deprecated uses, and non-anonymous def use handling. Build requires proper static linkage of generator registration.
