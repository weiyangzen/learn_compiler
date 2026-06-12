# Research: sources/rust/compiler/rustc_lint/src/async_fn_in_trait.rs

## Purpose

This file implements the `async_fn_in_trait` lint. It warns when a publicly reachable trait defines an `async fn`, because the desugared opaque future does not let the trait promise auto traits such as `Send` to downstream users.

## Important APIs/Data Structures

- `declare_lint!` defines `ASYNC_FN_IN_TRAIT` as warn-by-default.
- `declare_lint_pass!` defines `AsyncFnInTrait`.
- `LateLintPass::check_trait_item` inspects HIR trait items.
- `AsyncFnInTraitDiag` is the diagnostic payload imported from `crate::lints`.
- `suggest_desugaring_async_fn_to_impl_future_in_trait` constructs the replacement suggestion, here requesting `" + Send"`.

## Control Flow

`check_trait_item` matches trait items that are functions with an async header. It returns early when the return type notation feature is active, because that feature offers a better way to bound async trait return types. It then checks effective visibility and only lints items whose owner is publicly reachable.

For matching reachable async trait functions, it expects the lowered return type to be an opaque definition, asks trait-selection suggestion utilities to generate a desugaring to `fn -> impl Future + Send`, and emits the lint at the async span.

## Dependencies

The pass depends on HIR trait item representation, effective visibility queries, feature flags, trait-selection diagnostic suggestion helpers, and the lint diagnostic type from `crate::lints`. It needs type/lowering information sufficient to identify the opaque return definition.

## Integration Points

This late lint runs after effective visibility information is available. It integrates with trait-selection's suggestion machinery rather than locally formatting the async desugaring, keeping the diagnostic aligned with compiler knowledge of async-fn lowering.

## Risks

- The code assumes async trait functions lower to `FnRetTy::Return(TyKind::OpaqueDef(...))`; it avoids ICE by returning if that shape is absent.
- Reachability filtering is important: broadening it could warn on private implementation details, while narrowing it could miss public API hazards.
- Feature gating around return type notation can change lint behavior as that feature evolves.

## Test/Build Signals

Signals include UI lint tests for public versus private traits, suggestion text, and feature-gated return type notation behavior. Targeted checks are `x check compiler/rustc_lint` and `x test tests/ui/async-await tests/ui/lint` where async trait diagnostics live.
