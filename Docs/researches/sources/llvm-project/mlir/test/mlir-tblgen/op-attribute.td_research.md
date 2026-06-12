# Research: sources/llvm-project/mlir/test/mlir-tblgen/op-attribute.td

## Purpose
Comprehensive test for operation attribute/properties accessors, builders, verification, derived attrs, defaults, enum attrs, and typed arrays.

## Important APIs/Data Structures
Important records/classes include `Test_Dialect`; `NS_Op`; `SomeAttr`; `SomeAttrDef`; `AOp`; `Test2_Dialect`; `AgetOp`; `ApropOp`; .... It includes `mlir/IR/AttrTypeBase.td`; `mlir/IR/EnumAttr.td`; `mlir/IR/OpBase.td` .
Local definitions observed: `Test_Dialect`; `NS_Op`; `SomeAttr`; `SomeAttrDef`; `AOp`; `Test2_Dialect`; `AgetOp`; `ApropOp`; ....

## Control Flow
Lit invokes `mlir-tblgen` or related generators from the `RUN` lines, the TableGen records are parsed, generated output or diagnostics are streamed to FileCheck, and the `CHECK` prefixes assert the expected declarations, definitions, or errors.

## Dependencies
Depends on MLIR/LLVM TableGen includes (`mlir/IR/AttrTypeBase.td`; `mlir/IR/EnumAttr.td`; `mlir/IR/OpBase.td`) plus `mlir-tblgen`, `FileCheck`, and `not` for negative tests where present.

## Integration Points
Runs under the root MLIR lit configuration as a `.td` test and exercises TableGen backends used by dialect, op, attr/type, enum, interface, documentation, bytecode, or rewrite generation.

## Risks
Checks are often textual and sensitive to generated C++ formatting, diagnostic wording, record names, and line-number expectations; negative tests must preserve the exact failing construct.

## Test/Build Signals
RUN lines: `mlir-tblgen -gen-op-decls -I %S/../../include %s | FileCheck %s --check-prefix=DECL` | `mlir-tblgen -gen-op-defs -I %S/../../include %s | FileCheck %s --check-prefix=DEF` | `mlir-tblgen -print-records -I %S/../../include %s | FileCheck %s --check-prefix=RECORD`

Source length: 554 lines.
