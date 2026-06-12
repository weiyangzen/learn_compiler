# Research: sources/llvm-project/mlir/test/mlir-tblgen/op-decl-and-defs.td

## Purpose
Comprehensive test for generated op declarations/definitions covering traits, adaptors, builders, folding, properties, type inference, dialect types, and unusual op names.

## Important APIs/Data Structures
Important records/classes include `Test_Dialect`; `NS_Op`; `NS_AOp`; `NS_AttrSizedOperandOp`; `NS_BOp`; `NS_COp`; `NS_DOp`; `NS_EOp`; .... It includes `mlir/IR/AttrTypeBase.td`; `mlir/IR/OpBase.td`; `mlir/Interfaces/InferTypeOpInterface.td`; `mlir/Interfaces/SideEffectInterfaces.td` .
Local definitions observed: `Test_Dialect`; `NS_Op`; `NS_AOp`; `NS_AttrSizedOperandOp`; `NS_BOp`; `NS_COp`; `NS_DOp`; `NS_EOp`; ....

## Control Flow
Lit invokes `mlir-tblgen` or related generators from the `RUN` lines, the TableGen records are parsed, generated output or diagnostics are streamed to FileCheck, and the `CHECK` prefixes assert the expected declarations, definitions, or errors.

## Dependencies
Depends on MLIR/LLVM TableGen includes (`mlir/IR/AttrTypeBase.td`; `mlir/IR/OpBase.td`; `mlir/Interfaces/InferTypeOpInterface.td`; `mlir/Interfaces/SideEffectInterfaces.td`) plus `mlir-tblgen`, `FileCheck`, and `not` for negative tests where present.

## Integration Points
Runs under the root MLIR lit configuration as a `.td` test and exercises TableGen backends used by dialect, op, attr/type, enum, interface, documentation, bytecode, or rewrite generation.

## Risks
Checks are often textual and sensitive to generated C++ formatting, diagnostic wording, record names, and line-number expectations; negative tests must preserve the exact failing construct.

## Test/Build Signals
RUN lines: `mlir-tblgen -gen-op-decls -I %S/../../include %s | FileCheck %s` | `mlir-tblgen -gen-op-decls -op-include-regex="test.a_op" -I %S/../../include %s | FileCheck  %s --check-prefix=REDUCE_INC` | `mlir-tblgen -gen-op-decls -op-exclude-regex="test.a_op" -I %S/../../include %s | FileCheck  %s --check-prefix=REDUCE_EXC` | `mlir-tblgen -gen-op-defs -I %S/../../include %s | FileCheck %s --check-prefix=DEFS`

Source length: 553 lines.
