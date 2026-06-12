# Research: sources/llvm-project/mlir/test/python/dialects/transform_interpreter.py

## Purpose

`transform_interpreter.py` tests Python entry points for applying transform named sequences to payload modules and for resolving included named sequences.

## Important APIs/Data Structures

Important APIs are `interpreter.apply_named_sequence`, operation `.apply`, `interpreter.TransformOptions`, `NamedSequenceOp`, `YieldOp`, `any_op_t`, `Module.parse`, and `builtin.ModuleOp` construction.

## Control Flow

The `test_in_context` decorator creates a context and location per test. Early tests parse transform modules and apply them to themselves or separate payloads. Later tests set interpreter options, assert failure behavior, resolve includes across modules, test repeated includes, and check builtin module handling.

## Dependencies

Dependencies are `mlir.ir`, `mlir.dialects.transform.interpreter`, transform op classes, and builtin dialect bindings.

## Integration Points

The file verifies that Python-created or parsed transform scripts can be handed to the C++ transform interpreter from Python.

## Risks

Interpreter APIs are strict about root operation selection, top-level transform op policy, and symbol/include resolution. Failures are often diagnostics on stderr, so the test depends on combined output matching.

## Test/Build Signals

The `%PYTHON | FileCheck` run checks labels, printed payload/transform fragments, include expansion behavior, and expected failure diagnostics.
