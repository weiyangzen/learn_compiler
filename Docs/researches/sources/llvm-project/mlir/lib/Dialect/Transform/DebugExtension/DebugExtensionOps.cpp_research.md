# Research: sources/llvm-project/mlir/lib/Dialect/Transform/DebugExtension/DebugExtensionOps.cpp

## Purpose
Implements debug operations for the Transform dialect extension. These operations emit remarks for payload operations, payload values, or transform parameters to make transform-script state visible in diagnostics.

## Important APIs/data structures
- Includes generated op classes from `DebugExtensionOps.cpp.inc`.
- `transform::EmitRemarkAtOp::apply` emits remarks at payload op or payload value locations.
- `transform::EmitParamAsRemarkOp::apply` formats transform parameters and emits a remark at the op itself or at anchored payload ops.
- Uses `TransformState`, `TransformResults`, `TransformRewriter`, and `DiagnosedSilenceableFailure`.

## Control Flow
`EmitRemarkAtOp` branches on whether the handle points to payload operations or payload values. Operation handles emit one remark per payload op. Value handles emit a remark at each value location and attach a note describing whether the value is a block argument or operation result. `EmitParamAsRemarkOp` stringifies parameters, optionally prefixes a message, and emits at either the transform op or anchor payload locations.

## Dependencies
Depends on Transform dialect debug op declarations, transform handle/value type interfaces, LLVM interleaved formatting, and MLIR diagnostic APIs.

## Integration Points
These ops are invoked by transform dialect execution. They do not transform payload IR; they provide observability through MLIR remarks and therefore integrate with diagnostic capture in tests and tools.

## Risks
The value-handle path asserts that non-operation handles are transform value handles. Diagnostics can be noisy for large handle sets. Parameter formatting depends on `state.getParams` printable values.

## Test/build signals
Tests should execute both operation-handle and value-handle remark ops, cover block argument and op result notes, emit parameter remarks with and without anchors, and verify success without payload mutation.
