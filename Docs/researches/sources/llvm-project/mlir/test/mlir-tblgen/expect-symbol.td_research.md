# Research: sources/llvm-project/mlir/test/mlir-tblgen/expect-symbol.td

## Purpose
Negative rewrite-pattern test for symbol binding expectations in generated rewriters.

## Important APIs/Data Structures
Important records/classes include `Test_Dialect`; `OpA`; `OpB`. It includes `mlir/IR/OpBase.td`; `mlir/IR/PatternBase.td` .
Local definitions observed: `Test_Dialect`; `OpA`; `OpB`.

## Control Flow
Lit invokes `mlir-tblgen` or related generators from the `RUN` lines, the TableGen records are parsed, generated output or diagnostics are streamed to FileCheck, and the `CHECK` prefixes assert the expected declarations, definitions, or errors.

## Dependencies
Depends on MLIR/LLVM TableGen includes (`mlir/IR/OpBase.td`; `mlir/IR/PatternBase.td`) plus `mlir-tblgen`, `FileCheck`, and `not` for negative tests where present.

## Integration Points
Runs under the root MLIR lit configuration as a `.td` test and exercises TableGen backends used by dialect, op, attr/type, enum, interface, documentation, bytecode, or rewrite generation.

## Risks
Checks are often textual and sensitive to generated C++ formatting, diagnostic wording, record names, and line-number expectations; negative tests must preserve the exact failing construct.

## Test/Build Signals
RUN lines: `not mlir-tblgen -gen-rewriters -I %S/../../include %s 2>&1 | FileCheck %s`

Source length: 19 lines.
