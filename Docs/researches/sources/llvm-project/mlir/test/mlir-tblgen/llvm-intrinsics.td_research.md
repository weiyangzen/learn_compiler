# Research: sources/llvm-project/mlir/test/mlir-tblgen/llvm-intrinsics.td

## Purpose
Tests MLIR TableGen generation of LLVM intrinsic operation definitions from LLVM intrinsic records.

## Important APIs/Data Structures
Important records/classes include the records declared in the file. It includes no external TableGen include files .

## Control Flow
Lit invokes `mlir-tblgen` or related generators from the `RUN` lines, the TableGen records are parsed, generated output or diagnostics are streamed to FileCheck, and the `CHECK` prefixes assert the expected declarations, definitions, or errors.

## Dependencies
Depends on MLIR/LLVM TableGen includes (none listed) plus `mlir-tblgen`, `FileCheck`, and `not` for negative tests where present.

## Integration Points
Runs under the root MLIR lit configuration as a `.td` test and exercises TableGen backends used by dialect, op, attr/type, enum, interface, documentation, bytecode, or rewrite generation.

## Risks
Checks are often textual and sensitive to generated C++ formatting, diagnostic wording, record names, and line-number expectations; negative tests must preserve the exact failing construct.

## Test/Build Signals
RUN lines: `cat %S/../../../llvm/include/llvm/IR/Intrinsics.td \` | `| grep -v "llvm/IR/Intrinsics" \` | `| mlir-tblgen -gen-llvmir-intrinsics -I %S/../../../llvm/include/ --llvmir-intrinsics-filter=ptrmask \` | `| FileCheck %s` | ...

Source length: 99 lines.
