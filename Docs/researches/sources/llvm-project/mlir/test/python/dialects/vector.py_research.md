# Research: sources/llvm-project/mlir/test/python/dialects/vector.py

## Purpose

`vector.py` tests selected vector dialect Python builders and enum handling.

## Important APIs/Data Structures

Important APIs are `vector.PrintOp`, `vector.TransferReadOp`, `vector.CombiningKind`, `func.FuncOp.from_py_func`, builtin module construction, memref/tensor/vector types, and affine/permutation map support as needed by transfer reads.

## Control Flow

The runner creates and prints a module for each test. Tests emit vector print operations, transfer reads with masks/permutation/default values, and checks that bit-enum combining kinds combine and print as expected.

## Dependencies

Dependencies are `mlir.ir`, `mlir.dialects.builtin`, `func`, and `vector`.

## Integration Points

The file confirms vector dialect op builders integrate with function construction and Python enum wrappers.

## Risks

Transfer operations have complex operands and optional attributes, so builder overload or type inference regressions are likely. Enum spelling changes can also break textual checks.

## Test/Build Signals

The `%PYTHON | FileCheck` run validates vector print, transfer read, and combining-kind output.
