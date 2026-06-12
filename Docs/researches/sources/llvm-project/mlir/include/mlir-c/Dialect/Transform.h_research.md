# Research: sources/llvm-project/mlir/include/mlir-c/Dialect/Transform.h

## Purpose
This header exposes the Transform dialect to C clients, including dialect registration, Transform dialect types, transform state/result accessors, and fallback interface attachment callbacks.

## Important APIs/Data Structures
- `MLIR_DECLARE_CAPI_DIALECT_REGISTRATION(Transform, transform)` declares the dialect handle.
- Opaque handles: `MlirTransformResults`, `MlirTransformRewriter`, and `MlirTransformState`.
- `MlirDiagnosedSilenceableFailure` mirrors transform operation outcomes: success, silenceable failure, and definite failure.
- Type helpers cover `AnyOpType`, `AnyParamType`, `AnyValueType`, `OperationType`, and `ParamType`.
- `MlirTransformOpInterfaceCallbacks` and `MlirPatternDescriptorOpInterfaceCallbacks` let external code attach fallback models by operation name.

## Control Flow
External transform ops are applied through callbacks. The `apply` callback receives the operation, transform rewriter, result sink, transform state, and user data, then returns a diagnosed failure state. Pattern descriptor callbacks populate rewrite pattern sets, optionally using transform state.

## Dependencies
It depends on `mlir-c/IR.h`, `mlir-c/Interfaces.h`, `mlir-c/Rewrite.h`, and `mlir-c/Support.h`.

## Integration Points
The header connects C clients to Transform dialect execution, rewrite infrastructure, type IDs, payload operation/value iteration, and extensible interface registration.

## Risks
Callback lifetime and `userData` ownership must match the optional construct/destruct callbacks. Result setters require arrays with valid MLIR handles, and interface fallback attachment is context-specific.

## Test/Build Signals
Signals include C tests that load Transform, create/check Transform dialect types, attach fallback interface models, populate transform results, and verify callback invocation during transform interpretation.
