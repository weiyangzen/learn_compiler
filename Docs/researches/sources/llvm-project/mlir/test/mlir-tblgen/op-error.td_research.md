# Research: sources/llvm-project/mlir/test/mlir-tblgen/op-error.td

## Purpose
Negative test matrix for malformed op definitions, duplicate names, defaults ordering, and missing dependent traits/interfaces.

## Important APIs/Data Structures
Important records/classes include `Test_Dialect`; `OpInsMissing`; `OpDefaultValueNotTrailing`; `OpDefaultValueNotTrailing`; `OpWithDuplicatedArgNames`; `OpWithDuplicatedResultNames`; `OpWithDuplicatedArgResultNames`; `OpWithDuplicatedArgResultNames`; .... It includes `mlir/IR/OpBase.td` .
Local definitions observed: `Test_Dialect`; `OpInsMissing`; `OpDefaultValueNotTrailing`; `OpDefaultValueNotTrailing`; `OpWithDuplicatedArgNames`; `OpWithDuplicatedResultNames`; `OpWithDuplicatedArgResultNames`; `OpWithDuplicatedArgResultNames`; ....

## Control Flow
Lit invokes `mlir-tblgen` or related generators from the `RUN` lines, the TableGen records are parsed, generated output or diagnostics are streamed to FileCheck, and the `CHECK` prefixes assert the expected declarations, definitions, or errors.

## Dependencies
Depends on MLIR/LLVM TableGen includes (`mlir/IR/OpBase.td`) plus `mlir-tblgen`, `FileCheck`, and `not` for negative tests where present.

## Integration Points
Runs under the root MLIR lit configuration as a `.td` test and exercises TableGen backends used by dialect, op, attr/type, enum, interface, documentation, bytecode, or rewrite generation.

## Risks
Checks are often textual and sensitive to generated C++ formatting, diagnostic wording, record names, and line-number expectations; negative tests must preserve the exact failing construct.

## Test/Build Signals
RUN lines: `not mlir-tblgen -gen-op-decls -I %S/../../include -DERROR1 %s 2>&1 | FileCheck --check-prefix=ERROR1 %s` | `not mlir-tblgen -gen-op-decls -I %S/../../include -DERROR2 %s 2>&1 | FileCheck --check-prefix=ERROR2 %s` | `not mlir-tblgen -gen-op-decls -I %S/../../include -DERROR3 %s 2>&1 | FileCheck --check-prefix=ERROR3 %s` | `not mlir-tblgen -gen-op-decls -I %S/../../include -DERROR4 %s 2>&1 | FileCheck --check-prefix=ERROR4 %s` | ...

Source length: 126 lines.
