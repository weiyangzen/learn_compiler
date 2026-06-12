# Research: sources/llvm-project/mlir/test/mlir-tblgen/gen-dialect-doc.td

## Purpose
Tests generated dialect documentation including TOC insertion, op groups, traits, interfaces, attrs, types, and enums.

## Important APIs/Data Structures
Important records/classes include `Test_Dialect`; `OpGroupA`; `ADOp`; `AAOp`; `OpGroupB`; `ACOp`; `ABOp`; `AEOp`; .... It includes `mlir/IR/OpBase.td`; `mlir/IR/AttrTypeBase.td`; `mlir/IR/EnumAttr.td`; `mlir/Interfaces/SideEffectInterfaces.td` .
Local definitions observed: `Test_Dialect`; `OpGroupA`; `ADOp`; `AAOp`; `OpGroupB`; `ACOp`; `ABOp`; `AEOp`; ....

## Control Flow
Lit invokes `mlir-tblgen` or related generators from the `RUN` lines, the TableGen records are parsed, generated output or diagnostics are streamed to FileCheck, and the `CHECK` prefixes assert the expected declarations, definitions, or errors.

## Dependencies
Depends on MLIR/LLVM TableGen includes (`mlir/IR/OpBase.td`; `mlir/IR/AttrTypeBase.td`; `mlir/IR/EnumAttr.td`; `mlir/Interfaces/SideEffectInterfaces.td`) plus `mlir-tblgen`, `FileCheck`, and `not` for negative tests where present.

## Integration Points
Runs under the root MLIR lit configuration as a `.td` test and exercises TableGen backends used by dialect, op, attr/type, enum, interface, documentation, bytecode, or rewrite generation.

## Risks
Checks are often textual and sensitive to generated C++ formatting, diagnostic wording, record names, and line-number expectations; negative tests must preserve the exact failing construct.

## Test/Build Signals
RUN lines: `mlir-tblgen -gen-dialect-doc -I %S/../../include -dialect=test %s | FileCheck %s` | `mlir-tblgen -gen-dialect-doc -I %S/../../include -dialect=test_toc %s | FileCheck %s --check-prefix=CHECK_TOC`

Source length: 186 lines.
