# Research: sources/llvm-project/mlir/test/python/dialects/pdl_ops.py

## Purpose
This file tests Python builders for PDL pattern operations and rewrite constructs. It covers operation matching, attributes, types, operands/results ranges, rewrites with roots and arguments, native rewrites/constraints, replacement, and erase.

## Important APIs/data structures
Key APIs include `PatternOp`, `AttributeOp`, `TypeOp`, `TypesOp`, `OperandOp`, `OperandsOp`, `OperationOp`, `ResultOp`, `ResultsOp`, `RewriteOp`, `ReplaceOp`, `ApplyNativeRewriteOp`, `ApplyNativeConstraintOp`, `EraseOp`, and `RangeType.get(ValueType.get())`.

## Control flow
Each test creates a module, inserts a `pdl.pattern`, builds pattern body operations under insertion points, optionally adds rewrite bodies, and prints the resulting module for FileCheck.

## Dependencies
Dependencies are core MLIR IR and `mlir.dialects.pdl`.

## Integration points
The file validates generated PDL Python builders and their assembly forms. It also checks rewrite-root inference versus explicit root selection, body creation via `rewrite.add_body()`, and passing PDL values to native callbacks.

## Risks
PDL printing has many optional spaces and type annotations, making FileCheck sensitive to assembly-format changes. Rewrite builders have overloaded forms; regressions can swap inferred roots or argument typing.

## Test/build signals
The lit command is `%PYTHON %s | FileCheck %s`. Passing output includes multiple `pdl.pattern` blocks with expected `operation`, `rewrite`, `replace`, `apply_native_rewrite`, `apply_native_constraint`, `erase`, `results`, and range-type syntax.
