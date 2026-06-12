# Research: sources/rust/compiler/rustc_ty_utils/src/sig_types.rs

## Purpose

`sig_types.rs` offers a span-preserving walker over all types and predicates in an item's signature or declaration surface. It is used by consumers such as opaque type collection that need both semantic types and source spans.

## Important APIs and Data Structures

- `SpannedTypeVisitor` defines a `visit(span, value)` callback over `TypeVisitable` values.
- `walk_types` is the exported traversal entry point.
- The function visits function signatures, aliases, constants/statics, opaque bounds, ADT self/field types, impl self/trait refs, trait predicates, and trait alias predicates.

## Control Flow

`walk_types` dispatches on `DefKind`. Functions manually visit output and input types using HIR spans and then explicit predicates. Aliases and value items visit their written type if present, then predicates. Opaque types visit explicit item bounds. ADTs visit the nominal ADT type, each field type, and predicates. Impl items visit trait args for trait impls, then the self type and predicates. Trait and trait aliases visit predicates only. Some hidden body-only def kinds are skipped, and unsupported parameter/field-like def kinds trigger `span_bug`.

The walker bails out early for suggestable inferred `_` output or item types to avoid cycles through `type_of` and opaque collection when type checking will report an error anyway.

## Dependencies

The module depends on HIR nodes and spans, `DefKind`, type and predicate queries, `TypeVisitable`, `VisitorResult`, `try_visit`, and `Unnormalized` wrappers.

## Integration Points

It is used by `opaque_types.rs` and is suitable for privacy, opaque, or signature analyses that need to visit exactly the public/type-level surface of an item with good spans.

## Risks

Def-kind coverage must stay synchronized with compiler uses; unhandled kinds intentionally ICE to force review. Visiting `type_of` in the presence of `_` can induce cycles, hence the infer-type guards. Span fidelity depends on manual HIR/type pairing, especially for function inputs and outputs.

## Test and Build Signals

Signals include opaque collection and privacy tests with precise spans, functions with inferred return errors avoiding query cycles, impl trait refs with generic args, ADT fields and predicates being visited, and no unexpected `span_bug` for supported item kinds.
