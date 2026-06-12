# Research: sources/llvm-project/mlir/test/python/dialects/affine.py

## Purpose
This Python test exercises MLIR affine dialect bindings and helper APIs. It verifies construction and printing of affine load/store, delinearize, affine loops, loop sugar, affine if, insertion-point handling, and selected error messages.

## Important APIs/Data Structures
The file uses `Context`, `Location`, `Module`, `InsertionPoint`, affine expressions/maps/sets, `func.FuncOp.from_py_func`, `arith`, `memref`, `mlir.extras.types`, and affine operations such as `AffineStoreOp`, `AffineLoadOp`, `AffineForOp`, `AffineYieldOp`, `AffineIfOp`, `AffineDelinearizeIndexOp`, and `affine.for_` sugar.

## Control Flow
Each decorated test creates a module in a fresh context, emits operations through Python builders, prints the module, and FileCheck validates textual IR. Error tests attempt invalid `AffineForOp` construction and assert exact `ValueError` messages. The insertion-point test creates an `AffineIfOp` before an existing constant and checks printed ordering.

## Dependencies
The test depends on MLIR Python core IR bindings, affine/func/arith/memref dialect bindings, extras type helpers, and FileCheck.

## Integration Points
This file protects user-facing affine builder ergonomics in Python. It validates that Python APIs correctly lower to canonical affine IR syntax and enforce argument validation before invalid IR is built.

## Risks
Checks are sensitive to printed IR formatting and exact exception text. The affine loop sugar relies on Python iteration behavior and insertion-point management, so subtle builder changes can affect output structure.

## Test/Build Signals
The run line is `%PYTHON %s | FileCheck %s`. Passing means the constructed modules print as expected and invalid builder combinations raise the checked errors.
