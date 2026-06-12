# Research: sources/llvm-project/mlir/python/mlir/dialects/linalg/opdsl/lang/dsl.py

## Purpose
User-facing OpDSL decorator/emission layer for defining Linalg structured operations in Python.

## Important APIs/Data Structures
`bind_op_def`, `current_op_def`, `DefinedOpCallable`, `linalg_structured_op`, `domain`, `implements`, `defines`.

## Control Flow
Decorator introspects default operands, registers them in a `LinalgOpDef`, runs the function in thread-local definition context, then returns a callable that configures and emits generic or named Linalg IR.

## Dependencies
MLIR IR, ODS value helpers, comprehension/config/emitter modules, `contextmanager`, `functools`, `inspect`, and `threading`.

## Integration Points
Used by core named ops and runtime custom OpDSL libraries; dispatches into emitter functions.

## Risks
Recursive definitions are disallowed; composite op emission is unimplemented; registered named ops take precedence unless `emit_generic` is set.

## Test/Build Signals
Decorator success/failure cases, metadata helpers, generic fallback for unregistered ops, and named emission for registered ops.
