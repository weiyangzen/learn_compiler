# Research: sources/rust/compiler/rustc_lint/src/autorefs.rs

## Purpose

This file implements the `dangerous_implicit_autorefs` lint. It detects implicit references created from dereferences of raw pointers, especially through indexing, field projection, method calls annotated with `#[rustc_no_implicit_refs]`, or raw address-of expressions. The lint is deny-by-default because implicit references can impose aliasing and validity requirements that raw-pointer code may not satisfy.

## Important APIs/Data Structures

- `declare_lint!` defines `DANGEROUS_IMPLICIT_AUTOREFS` as deny-by-default and reportable in external macros.
- `declare_lint_pass!` defines `ImplicitAutorefs`.
- `LateLintPass::check_expr` inspects HIR expressions and type-checking adjustments.
- `peel_place_mappers` strips indexing and field projections to find the base expression.
- `peel_derefs_adjustments` removes leading deref adjustments while preserving the final non-deref adjustment.
- `has_implicit_borrow` recognizes `Adjust::Borrow(AutoBorrow::Ref)` and overloaded deref adjustments as implicit borrow origins.
- Diagnostic payloads come from `crate::lints`: origin, method note, and suggestion structs.

## Control Flow

`check_expr` first filters expressions to forms that can hide an implicit borrow: raw address-of a deref, index, method call, or field projection. It identifies the inner expression, then looks up type-checker adjustments for that inner HIR id. The lint matches only when leading deref adjustments can be peeled, exactly one remaining adjustment represents an implicit borrow or overloaded deref, the peeled place base is a unary dereference, and the dereferenced expression has raw-pointer type.

For method calls, it additionally requires the resolved method to carry `#[rustc_no_implicit_refs]`; non-method cases are allowed through. When all conditions match, it emits a span lint at the source callsite, includes the raw pointer span/type, distinguishes overloaded deref from autoref origins, optionally notes the annotated method, and suggests inserting an explicit `&`/`&mut` around the inner expression.

## Dependencies

The pass depends on HIR expressions, AST borrow/unary operators, type-checking adjustment tables, raw pointer type queries, method resolution via type-dependent def ids, rustc-internal attributes, and lint diagnostic structs.

## Integration Points

This is a late lint because it needs type-checking adjustments and raw-pointer type information. It integrates with compiler-internal method attributes through `RustcNoImplicitAutorefs` and with diagnostics generated from `crate::lints`.

## Risks

- Adjustment matching is subtle; missing an adjustment shape can produce false negatives, while overmatching can warn on safe implicit borrows.
- The lint reasons over HIR and adjusted types, so changes in autoderef/autoref lowering or method-call adjustment recording can affect behavior.
- Suggestions for raw-address cases need to preserve the original deref shape, tracked by `is_coming_from_deref`.
- External macro reporting means spans must be robust across macro expansion contexts.

## Test/Build Signals

Signals should include UI tests for raw pointer indexing, field projection, method-call attributes, overloaded deref, mutable and shared borrows, macro-origin spans, and suggestions. Targeted checks are `x check compiler/rustc_lint` and lint UI tests covering `dangerous_implicit_autorefs`.
