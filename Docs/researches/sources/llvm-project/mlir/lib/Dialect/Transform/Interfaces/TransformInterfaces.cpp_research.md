# Research: sources/llvm-project/mlir/lib/Dialect/Transform/Interfaces/TransformInterfaces.cpp

## Purpose
This file implements the runtime infrastructure for Transform dialect interfaces. It manages mappings between Transform IR handles and payload IR entities, applies transform operations, tracks payload rewrites, models memory effects, verifies interface contracts, and exposes the `applyTransforms` entry point.

## Important APIs/data structures
- `TransformState` owns scoped mappings for operation handles, value handles, and parameter handles, plus invalidated-handle tracking and options.
- `TransformResults` stores per-result operation, value, or parameter mappings produced by a transform op.
- `TrackingListener`, `ErrorCheckingTrackingListener`, and `TransformRewriter` keep handle mappings synchronized with payload erasures and replacements.
- `TransformState::Extension` allows scoped extensions such as the PDL pattern applicator.
- Effect helpers include `consumesHandle`, `producesHandle`, `onlyReadsHandle`, `modifiesPayload`, `onlyReadsPayload`, `isHandleConsumed`, `doesModifyPayload`, and `doesReadPayload`.
- Verification helpers cover `TransformOpInterface`, top-level transform op traits, param-producer traits, normal forms, and `applyToOne` result contracts.

## Control flow
- `applyTransforms` validates top-level transform shape, constructs `TransformState`, optionally initializes it, applies the root transform, and optionally exports state.
- `TransformState::applyTransform` performs expensive invalidation checks when enabled, identifies consumed operands, prepares an error-checking tracking listener and rewriter, invokes the op's `apply`, handles tracking failures, forgets consumed mappings, and installs result mappings.
- Mapping functions dispatch by transform type interface: operation handles map to `Operation *`, value handles to `Value`, and parameter handles to `Attribute`.
- Replacement callbacks update reverse mappings and either replace tracked payload objects or mark erased op handles for compaction.
- Region and top-level helpers map block arguments, forward terminator operands, remap nested effects to operands, and prepare ragged mapping vectors.

## Dependencies
- Transform interface headers and generated interface includes.
- MLIR diagnostics, operation and pattern-rewrite infrastructure, cast interfaces, side-effect interfaces, and transform utility declarations.
- LLVM STL extras, scope exit, iterator utilities, debug logging, interleaved ranges, and error handling.

## Integration points
- All Transform dialect operations and extensions rely on this file for `TransformState`, `TransformResults`, effect helpers, and interpreter entry.
- Greedy rewrites, dialect conversion, and other payload-mutating operations use `TransformRewriter` and tracking listeners to keep handles coherent.
- `TransformTypes.cpp` uses normal-form verification utilities from this implementation.
- `TransformOps.cpp` uses region helpers, effect helpers, consume analysis, and the named top-level transform application path.

## Risks
- Incorrect memory effect declarations on transform ops can break consume tracking, invalidation diagnostics, and verifier assumptions.
- Payload replacement tracking is heuristic when an operation is replaced by values; replacement discovery depends on common defining ops, cast skipping, constant-like ops, or `FindPayloadReplacementOpInterface`.
- Consumed handles invalidate handles to nested payload operations and values; expensive checks are needed to catch misuse but can cost more runtime.
- Scoped mappings must respect isolated-from-above regions; out-of-scope lookup behavior is delicate.
- Listener errors may be silenced for operations that do not opt into reporting, which can mask lost handle updates by design.

## Test/build signals
- Build signal is successful compilation of `MLIRTransformDialectInterfaces` and generated interface implementations.
- Tests should stress handle mapping, consumed-handle invalidation, repeated payload detection, value-handle replacement, erased operation compaction, top-level transform verification, memory effect verifier diagnostics, normal-form checks, and `applyTransforms` state import/export behavior.
