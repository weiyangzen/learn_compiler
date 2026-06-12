# Research: sources/llvm-project/mlir/test/mlir-tblgen/enums-gen.td

## Purpose
Tests enum declaration/definition generation for bit enums, grouped bits, non-keyword cases, quoted printing, and integer-width enum classes.

## Important APIs/Data Structures
Important records/classes include `None`; `Bit0`; `Bit1`; `Bit2`; `Bit3`; `BitGroup`; `MyBitEnum`; `NonKeywordBit`; .... It includes `mlir/IR/EnumAttr.td`; `mlir/IR/OpBase.td` .
Local definitions observed: `None`; `Bit0`; `Bit1`; `Bit2`; `Bit3`; `BitGroup`; `MyBitEnum`; `NonKeywordBit`; ....

## Control Flow
Lit invokes `mlir-tblgen` or related generators from the `RUN` lines, the TableGen records are parsed, generated output or diagnostics are streamed to FileCheck, and the `CHECK` prefixes assert the expected declarations, definitions, or errors.

## Dependencies
Depends on MLIR/LLVM TableGen includes (`mlir/IR/EnumAttr.td`; `mlir/IR/OpBase.td`) plus `mlir-tblgen`, `FileCheck`, and `not` for negative tests where present.

## Integration Points
Runs under the root MLIR lit configuration as a `.td` test and exercises TableGen backends used by dialect, op, attr/type, enum, interface, documentation, bytecode, or rewrite generation.

## Risks
Checks are often textual and sensitive to generated C++ formatting, diagnostic wording, record names, and line-number expectations; negative tests must preserve the exact failing construct.

## Test/Build Signals
RUN lines: `mlir-tblgen -gen-enum-decls -I %S/../../include %s | FileCheck %s --check-prefix=DECL` | `mlir-tblgen -gen-enum-defs -I %S/../../include %s | FileCheck %s --check-prefix=DEF`

Source length: 164 lines.
