# Research: sources/llvm-project/mlir/test/mlir-translate/import-diagnostics.ll

## Purpose
This LLVM IR test verifies diagnostic filtering for `mlir-translate -import-llvm`. It checks how warnings and errors are emitted under `-error-diagnostics-only`, default diagnostics, and `-emit-expensive-warnings`.

## Important APIs/Data Structures
The file contains three split LLVM IR modules. The first has loop metadata with a typo-like metadata node to trigger a warning. The second has malformed or unsupported TBAA metadata expected to trigger an error. The third declares and calls `llvm.dbg.value` with a `DIArgList` expression that is dropped and only warns under expensive warnings.

## Control Flow
The test is driven by three `not mlir-translate` run lines. `-split-input-file` feeds each module independently. FileCheck prefixes assert that ordinary warnings are suppressed by `-error-diagnostics-only`, default diagnostics still include relevant warnings/errors, and expensive warnings are emitted only with `-emit-expensive-warnings`.

## Dependencies
The file depends on LLVM IR parsing, the MLIR LLVMIR importer, diagnostic classification in `mlir-translate`, FileCheck, and the split-input-file test convention.

## Integration Points
This test protects user-facing importer diagnostics, especially the boundary between warnings, errors, and expensive warnings. It is relevant to tools that import LLVM IR into MLIR and need stable diagnostic filtering.

## Risks
Diagnostic classification changes can break the test. The test intentionally uses invalid or partially unsupported metadata, so updates to importer support may change whether a case warns, errors, or succeeds.

## Test/Build Signals
Passing requires all three `not mlir-translate` invocations to fail as expected and emit/suppress warnings according to the checked prefixes `ERROR`, `DEFAULT`, and `EXPENSIVE`.
