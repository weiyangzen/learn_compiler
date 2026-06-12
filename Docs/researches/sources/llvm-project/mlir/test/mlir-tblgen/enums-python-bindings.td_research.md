# Research: sources/llvm-project/mlir/test/mlir-tblgen/enums-python-bindings.td

## Purpose
Tests Python binding generation for integer enums, bit enums, and enum attribute builders.

## Important APIs/Data Structures
Important records/classes include `Test_Dialect`; `One`; `Two`; `NegOne`; `MyEnum`; `TestMyEnum_Attr`; `One64`; `Two64`; .... It includes `mlir/IR/EnumAttr.td` .
Local definitions observed: `Test_Dialect`; `One`; `Two`; `NegOne`; `MyEnum`; `TestMyEnum_Attr`; `One64`; `Two64`; ....

## Control Flow
Lit invokes `mlir-tblgen` or related generators from the `RUN` lines, the TableGen records are parsed, generated output or diagnostics are streamed to FileCheck, and the `CHECK` prefixes assert the expected declarations, definitions, or errors.

## Dependencies
Depends on MLIR/LLVM TableGen includes (`mlir/IR/EnumAttr.td`) plus `mlir-tblgen`, `FileCheck`, and `not` for negative tests where present.

## Integration Points
Runs under the root MLIR lit configuration as a `.td` test and exercises TableGen backends used by dialect, op, attr/type, enum, interface, documentation, bytecode, or rewrite generation.

## Risks
Checks are often textual and sensitive to generated C++ formatting, diagnostic wording, record names, and line-number expectations; negative tests must preserve the exact failing construct.

## Test/Build Signals
RUN lines: `mlir-tblgen -gen-python-enum-bindings %s -I %S/../../include | FileCheck %s`

Source length: 115 lines.
