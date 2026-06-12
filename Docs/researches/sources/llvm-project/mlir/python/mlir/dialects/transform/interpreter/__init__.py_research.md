# Research: sources/llvm-project/mlir/python/mlir/dialects/transform/interpreter/__init__.py

## Purpose
This module exposes a small Python facade for the native transform interpreter extension. It normalizes Python `Operation` and `OpView` inputs before calling C-extension functions that apply transform sequences or merge transform modules.

## Important APIs/Data Structures
`TransformOptions` is an alias to the extension's options object. `_unpack_operation` converts either an `Operation` or any object with an `.operation` property into the underlying operation. `apply_named_sequence` invokes a named transform sequence, and `copy_symbols_and_merge_into` merges symbols from one module-like operation into another.

## Control Flow
`apply_named_sequence` maps `_unpack_operation` across `payload_root`, `transform_root`, and `transform_module`, then chooses the extension overload depending on whether `transform_options` is present. `copy_symbols_and_merge_into` similarly unwraps both operands before calling the native helper.

## Dependencies
The only Python-level dependencies are `mlir.ir.Operation` and `_mlirTransformInterpreter` from `mlir._mlir_libs`. All semantic checking and mutation are delegated to that extension.

## Integration Points
This file is the Python entry point connecting transform scripts emitted by modules such as `transform.extras` to native MLIR transform interpreter execution. It also supports workflows that assemble multiple transform modules by merging symbols before application.

## Risks
`_unpack_operation` assumes non-`Operation` inputs expose `.operation`; invalid objects fail with attribute errors rather than a tailored diagnostic. The functions mutate payload/module IR through native code, so callers need correct lifetime and context ownership.

## Test/Build Signals
There are no inline lit directives. Useful signals are successful import of `_mlirTransformInterpreter`, Python transform interpreter tests that apply a named sequence, and C/API transform interpreter tests in the wider MLIR test suite.
