# Research: sources/rust/src/tools/clippy/clippy_lints/src/needless_maybe_sized.rs

## Purpose
Finds `?Sized` bounds on type parameters that are made impossible by another bound requiring `Sized`, either directly or through supertraits.

## Important APIs/data structures
`NEEDLESS_MAYBE_SIZED` is a late lint. `Bound` records the bounded parameter `DefId`, its `Ident`, the trait bound, and source positions needed for bound removal. `type_param_bounds` enumerates trait bounds in generic predicates. `path_to_sized_bound` recursively walks explicit super-predicates.

## Control flow
`check_generics` first records all `?Sized` bounds on type parameters. It then scans ordinary positive trait bounds on the same parameter, searches their supertrait chain for `Sized`, and emits a diagnostic on the unusable `?Sized` span.

## Dependencies
Uses rustc HIR generics, `DefIdMap`, trait predicate APIs, `ClauseKind::Trait`, `PredicatePolarity`, Clippy proc-macro filtering, and rustc bound-removal span helpers.

## Integration points
The lint integrates at `LateLintPass::check_generics`, so it applies to items with generic predicates and depends on language item lookup for `Sized`.

## Risks
False negatives occur for macro-generated bounds, unsupported predicate shapes, or trait requirements not visible through explicit super-predicates. The fix is `MaybeIncorrect` because users may need to change the `Sized`-requiring bound instead of deleting `?Sized`.

## Test/build signals
Tests should include direct `T: Sized + ?Sized`, indirect supertraits, where clauses, multiple parameters, proc-macro spans, and suggestion spans for bound removal.
