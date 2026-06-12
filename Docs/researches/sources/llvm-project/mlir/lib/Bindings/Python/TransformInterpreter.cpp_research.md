# Research: sources/llvm-project/mlir/lib/Bindings/Python/TransformInterpreter.cpp

## Purpose
This file defines the `_mlirTransformInterpreter` Python extension for applying Transform dialect named sequences and merging symbols between operations.

## Important APIs/data structures
`PyTransformOptions` owns an `MlirTransformOptions` handle, destroys it on wrapper destruction, supports move-only semantics, and exposes `expensive_checks` and `enforce_single_top_level_transform_op` properties. The module exports `apply_named_sequence(payload_root, transform_root, transform_module, transform_options=...)` and `copy_symbols_and_merge_into(target, other)`.

## Control Flow
The module initializer calls `populateTransformInterpreterSubmodule`. `apply_named_sequence` captures diagnostics from the transform root context, calls `mlirTransformApplyNamedSequence`, prints any success diagnostics to stderr, and raises `ValueError` with collected diagnostics on failure. `copy_symbols_and_merge_into` captures diagnostics from the target context, calls `mlirMergeSymbolsIntoFromClone`, and raises `ValueError` on failure.

## Dependencies
The file depends on `mlir-c/Dialect/Transform/Interpreter.h`, `mlir-c/IR.h`, `mlir-c/Support.h`, Python diagnostic collection, IR wrappers, nanobind, and nanobind adaptors.

## Integration Points
The extension consumes core Python IR operation wrappers from `_mlir.ir`. It bridges Python code to the Transform dialect interpreter C API and symbol-merging utility, so it is typically used after transform dialect IR has been parsed or constructed.

## Risks
`PyTransformOptions` deletes copy construction but the binding default argument constructs a temporary options object, so import and default-call behavior should be verified. Diagnostics on successful transform application are written to stderr rather than surfaced as Python values. The function assumes payload, transform root, and transform module operations come from compatible contexts/modules as required by the C API.

## Test/build signals
Build signals include successful linking against the transform interpreter C API. Runtime tests should import the module, round-trip both options properties, apply a small valid named sequence, assert failure diagnostics for an invalid sequence, and merge symbols between compatible operations.
