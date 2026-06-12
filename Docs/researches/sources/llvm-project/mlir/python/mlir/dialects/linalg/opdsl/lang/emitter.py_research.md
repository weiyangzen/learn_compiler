# Research: sources/llvm-project/mlir/python/mlir/dialects/linalg/opdsl/lang/emitter.py

## Purpose
Lowers configured OpDSL structured ops to MLIR Python IR as `linalg.generic` or registered named ops.

## Important APIs/Data Structures
`prepare_common_structured_op`, `emit_generic_structured_op`, `emit_named_structured_op`, `_BodyBuilder`, `ValueList`.

## Control Flow
Validates arity, substitutes index attributes into affine maps, compresses symbols, infers explicit outs/result types, builds type mappings, emits generic regions or named ops, and evaluates scalar assignments into arithmetic/math/complex/index ops.

## Dependencies
MLIR IR, `func`, `linalg`, `math`, `arith`, `complex`, ODS helpers, scalar/config/comprehension modules, and NumPy.

## Integration Points
Called from `DefinedOpCallable`; consumes `LinalgStructuredOpConfig` and generated Linalg operation classes.

## Risks
Implicit output inference is not implemented; body builder supports only a subset of functions; symbolic shape replacement is limited.

## Test/Build Signals
Emit copy/fill/matmul/reduction/convolution generics and named ops, plus negative tests for missing outs and unsupported functions.
