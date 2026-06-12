# Research: sources/llvm-project/mlir/test/mlir-tblgen/attr-or-type-format.td

## Purpose
Comprehensive positive test for generated attr/type printers and parsers across literals, variables, optional groups, structs, enums, defaults, and custom parameters.

## Important APIs/Data Structures
Important records/classes include `Test_Dialect`; `TestAttr`; `TestType`; `AttrParamA`; `AttrParamB`; `TypeParamA`; `TypeParamB`; `AttrA`; .... It includes `mlir/IR/AttrTypeBase.td`; `mlir/IR/BuiltinAttributes.td`; `mlir/IR/EnumAttr.td`; `mlir/IR/OpBase.td` .
Local definitions observed: `Test_Dialect`; `TestAttr`; `TestType`; `AttrParamA`; `AttrParamB`; `TypeParamA`; `TypeParamB`; `AttrA`; ....

## Control Flow
Lit invokes `mlir-tblgen` or related generators from the `RUN` lines, the TableGen records are parsed, generated output or diagnostics are streamed to FileCheck, and the `CHECK` prefixes assert the expected declarations, definitions, or errors.

## Dependencies
Depends on MLIR/LLVM TableGen includes (`mlir/IR/AttrTypeBase.td`; `mlir/IR/BuiltinAttributes.td`; `mlir/IR/EnumAttr.td`; `mlir/IR/OpBase.td`) plus `mlir-tblgen`, `FileCheck`, and `not` for negative tests where present.

## Integration Points
Runs under the root MLIR lit configuration as a `.td` test and exercises TableGen backends used by dialect, op, attr/type, enum, interface, documentation, bytecode, or rewrite generation.

## Risks
Checks are often textual and sensitive to generated C++ formatting, diagnostic wording, record names, and line-number expectations; negative tests must preserve the exact failing construct.

## Test/Build Signals
RUN lines: `sed 's/DEFAULT_TYPE_PARSER/0/' %s | mlir-tblgen -gen-attrdef-defs -attrdefs-dialect=TestDialect -I %S/../../include | FileCheck %s --check-prefix=ATTR` | `sed 's/DEFAULT_TYPE_PARSER/0/' %s | mlir-tblgen -gen-typedef-defs -typedefs-dialect=TestDialect -I %S/../../include | FileCheck %s --check-prefix=TYPE` | `sed 's/DEFAULT_TYPE_PARSER/1/' %s | mlir-tblgen -gen-typedef-defs -typedefs-dialect=TestDialect -I %S/../../include | FileCheck %s --check-prefix=TYPE --check-prefix=DEFAULT_TYPE_PARSER`

Source length: 902 lines.
