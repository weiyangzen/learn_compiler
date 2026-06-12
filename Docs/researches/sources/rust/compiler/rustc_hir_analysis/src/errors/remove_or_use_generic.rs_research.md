# Research: sources/rust/compiler/rustc_hir_analysis/src/errors/remove_or_use_generic.rs

## Purpose
`errors/remove_or_use_generic.rs` adds recovery suggestions for impl generic parameters that are declared on an impl but not properly used in the impl self type. It suggests either removing an unused parameter or adding it to the self type and, when necessary, to the underlying struct/enum/union definition.

## Important APIs/Data Structures
- `ParamUsageVisitor` walks nested HIR to determine whether a target generic parameter is referenced inside impl item bodies or signatures.
- `suggest_to_remove_or_use_generic()` is the public helper that mutates an existing `Diag` with removal or use suggestions.
- The helper works with `GenericParamDef`, `GenericParamDefKind`, HIR impl generics, self type paths, path segment generic args, and ADT generics.

## Control Flow
The suggestion helper first locates the target generic parameter in the impl's generic parameter list. It then requires the impl self type to be a resolved path to a local-looking ADT definition (`struct`, `enum`, or `union`); otherwise it returns without suggesting.

It counts how many matching lifetime or type parameters exist on the ADT definition and how many are currently supplied in the impl self type's final path segment. A `ParamUsageVisitor` then scans impl item refs and nested HIR with `NestedFilter::All`, stopping early when it finds the parameter as a path resolution or lifetime reference.

If the parameter is not used in the impl body, the first suggestion removes it from the impl generics. If the self type can accept another argument, the helper also suggests appending the parameter to existing `<...>` args or creating new generic args. If the parameter is used in the impl body, it suggests adding it both to the impl self type and to the ADT's generic parameter list. Suggestions are emitted as single-span or multipart suggestions with `MaybeIncorrect` applicability.

## Dependencies
- Uses HIR visitor infrastructure, paths, lifetimes, generic args, `QPath`, `TyKind`, and `Res`.
- Uses `TyCtxt` for HIR node lookup, generics lookup, definition spans, and path strings.
- Mutates `rustc_errors::Diag` directly with `span_suggestion` and `multipart_suggestion`.
- Part of the `errors.rs` module tree and intended to enrich diagnostics such as unconstrained or unused impl generic parameter errors.

## Integration Points
- Impl validation code can call this helper after constructing an unconstrained/unused generic diagnostic.
- `errors.rs` declares generic parameter diagnostics whose emitted messages benefit from these suggestions.
- HIR ownership and nested filtering let the visitor see impl item uses that may justify adding the parameter rather than removing it.

## Risks
- The helper only handles self types that are simple resolved ADT paths; aliases, projections, primitives, and complex self types intentionally get no suggestion.
- Parameter counting separates lifetime and type parameters but does not handle const parameter suggestions in this path.
- When a parameter is used in the impl body, the multipart suggestion assumes the first two collected edits are self-type and ADT-definition edits; future edits must preserve that ordering.
- Adding a parameter to an ADT definition can be semver-significant and may be invalid for external or macro-generated definitions, so applicability is only `MaybeIncorrect`.
- Span computations for empty generics, existing generic args, and parameter removal rely on accurate HIR generics spans.

## Test/Build Signals
- UI tests should cover `impl<T> Struct {}` with unused `T`, existing `Struct<...>` args, no existing args, and body uses that require adding the parameter to the ADT definition.
- Lifetime-specific tests should cover removal and self-type insertion for lifetime params.
- Negative tests should verify no bad suggestion is emitted for non-ADT self types or complex self type paths.
- Suggestion tests should check multipart edit ordering and `MaybeIncorrect` applicability.
