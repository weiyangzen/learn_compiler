# Research: sources/llvm-project/mlir/test/python/dialects/emitc_dialect.py

## Purpose
This Python test smoke-checks EmitC dialect bindings for constant and add operations.

## Important APIs/Data Structures
It uses core IR bindings and `mlir.dialects.emitc`. Covered APIs are `emitc.ConstantOp`, `emitc.AddOp`, `IntegerType.get_signless`, and `IntegerAttr.get`.

## Control Flow
Each decorated test creates a fresh module and context, invokes the test callback inside the module body insertion point, and prints the resulting module. One test builds an integer constant; the other builds two constants and an `emitc.add`.

## Dependencies
The test depends on EmitC dialect Python bindings, core IR bindings, and FileCheck.

## Integration Points
This file protects Python construction for common EmitC operations, ensuring generated bindings accept expected operand/result/value arguments.

## Risks
The test only verifies construction and textual output for a simple i32 case. It does not cover C emission or broader EmitC operation semantics.

## Test/Build Signals
The run line is `%PYTHON %s | FileCheck %s`. Passing means the covered EmitC ops can be built and printed from Python.
