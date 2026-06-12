# Research: sources/llvm-project/mlir/test/mlir-tblgen/attr-or-type-builder-invalid.td

## Purpose
Negative test for invalid attr/type builder metadata where the type name cannot be fully resolved.

## Important APIs/Data Structures
Important records/classes include `Test_Dialect`; `InvalidType`; `TestParameter`; `InvalidTypeA`. It includes `mlir/IR/AttrTypeBase.td`; `mlir/IR/OpBase.td` .
Local definitions observed: `Test_Dialect`; `InvalidType`; `TestParameter`; `InvalidTypeA`.

## Control Flow
Lit invokes `mlir-tblgen` or related generators from the `RUN` lines, the TableGen records are parsed, generated output or diagnostics are streamed to FileCheck, and the `CHECK` prefixes assert the expected declarations, definitions, or errors.

## Dependencies
Depends on MLIR/LLVM TableGen includes (`mlir/IR/AttrTypeBase.td`; `mlir/IR/OpBase.td`) plus `mlir-tblgen`, `FileCheck`, and `not` for negative tests where present.

## Integration Points
Runs under the root MLIR lit configuration as a `.td` test and exercises TableGen backends used by dialect, op, attr/type, enum, interface, documentation, bytecode, or rewrite generation.

## Risks
Checks are often textual and sensitive to generated C++ formatting, diagnostic wording, record names, and line-number expectations; negative tests must preserve the exact failing construct.

## Test/Build Signals
RUN lines: `not mlir-tblgen -gen-typedef-defs -I %S/../../include %s 2>&1 | FileCheck %s -DFILE=%s`

Source length: 28 lines.
