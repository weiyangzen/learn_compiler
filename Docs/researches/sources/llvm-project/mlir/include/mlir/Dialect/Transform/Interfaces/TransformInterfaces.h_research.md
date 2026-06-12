# Research: sources/llvm-project/mlir/include/mlir/Dialect/Transform/Interfaces/TransformInterfaces.h

## Purpose
Defines the C++ runtime infrastructure for applying Transform dialect operations to payload IR: state, results, tracking listeners, transform traits, and side-effect resources.

## Important APIs/data structures
Core types are `TransformOptions`, `TransformState`, `TransformResults`, `TrackingListener`, `ErrorCheckingTrackingListener`, `TransformRewriter`, `ApplyToEachResultList`, `TransformMappingResource`, and `PayloadIRResource`. `MappedValue` is a `PointerUnion<Operation *, Attribute, Value>`. `TransformState` maintains direct/reverse mappings for operation handles, value handles, params, invalidated handles, region scopes, top-level mappings, and extensions.

## Control flow
`applyTransforms` creates state and applies a top-level transform. `TransformState::applyTransform` invokes `TransformOpInterface::apply`, checks handle invalidation, and updates mappings from `TransformResults`. Region scopes create stack frames for nested transform regions. `TransformEachOpTrait::apply` iterates target payload operations, calls `applyToOne`, checks partial results, transposes them, and propagates silenceable or definite failures.

## Dependencies
Depends on Transform failure utilities, `RaggedArray`, MLIR op definition/pattern rewriting, side effects, dialect conversion, and generated transform attr/type/op interface includes.

## Integration points
Every Transform dialect op implementation uses these classes to access mapped payload IR and report results. The tracking listener integrates with `RewriterBase` so pattern rewrites update handles. Memory effect helpers feed DCE/CSE, static check passes, and interpreter invalidation checks.

## Risks
Incorrect effects or result mappings can cause use-after-free of handles or stale payload pointers. Region-scope lifetime errors can expose out-of-scope mappings. Tracking replacement heuristics are conservative and can silenceably fail when replacement ops cannot be identified.

## Test/build signals
Tests should cover top-level application, nested region scopes, param/value/op mappings, handle invalidation, listener updates on erase/replace, nested consumption checks, and effect inference. ABI-breaking timestamp assertions catch iterator invalidation in debug builds.
