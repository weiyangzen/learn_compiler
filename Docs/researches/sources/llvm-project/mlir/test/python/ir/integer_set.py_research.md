# Research: sources/llvm-project/mlir/test/python/ir/integer_set.py

## Purpose
This test covers MLIR Python bindings for `IntegerSet`, including capsule conversion, construction, property access, printing, equality, and hashing.

## Important APIs/Data Structures
Important APIs are `IntegerSet.get`, affine expression builders for dims/symbols/constants, equality constraints, inequality constraints, `_CAPIPtr`, `IntegerSet._CAPICreate`, and properties such as dimensions, symbols, constraints, and equality flags.

## Control Flow
The `run` decorator creates a fresh context. Tests create integer sets from affine expressions, print textual forms, inspect properties, round-trip capsules, and compare hash/equality behavior.

## Dependencies
The file imports `gc` and `mlir.ir`. It relies on affine expression constructors exposed through the same IR module and on MLIR's integer-set printer.

## Integration Points
Integer sets integrate affine expressions with attributes and parsing APIs elsewhere in the Python bindings, especially `IntegerSetAttr`.

## Risks
The most sensitive areas are dimension/symbol count mismatches, equality-vs-inequality constraint flags, capsule ownership, and stable hashing for context-owned objects.

## Test/Build Signals
The lit directive is `%PYTHON %s | FileCheck %s`. Checks validate printed set syntax and property output.
