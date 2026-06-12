# Research: sources/llvm-project/mlir/test/mlir-tblgen/gen-op-doc.td

## Purpose
Tests operation documentation generation for an op with summary/description and operand/result docs.

## Important APIs/Data Structures
Important records/classes include `Foo_Dialect`; `Bar_Dialect`; `AOp`; `BOp`. It includes `mlir/IR/OpBase.td` .
Local definitions observed: `Foo_Dialect`; `Bar_Dialect`; `AOp`; `BOp`.

## Control Flow
Lit invokes `mlir-tblgen` or related generators from the `RUN` lines, the TableGen records are parsed, generated output or diagnostics are streamed to FileCheck, and the `CHECK` prefixes assert the expected declarations, definitions, or errors.

## Dependencies
Depends on MLIR/LLVM TableGen includes (`mlir/IR/OpBase.td`) plus `mlir-tblgen`, `FileCheck`, and `not` for negative tests where present.

## Integration Points
Runs under the root MLIR lit configuration as a `.td` test and exercises TableGen backends used by dialect, op, attr/type, enum, interface, documentation, bytecode, or rewrite generation.

## Risks
Checks are often textual and sensitive to generated C++ formatting, diagnostic wording, record names, and line-number expectations; negative tests must preserve the exact failing construct.

## Test/Build Signals
RUN lines: `mlir-tblgen -gen-op-doc -I %S/../../include -dialect=foo %s | FileCheck %s --check-prefix=CHECK-FOO` | `mlir-tblgen -gen-op-doc -I %S/../../include -dialect=bar %s | FileCheck %s --check-prefix=CHECK-BAR`

Source length: 20 lines.
