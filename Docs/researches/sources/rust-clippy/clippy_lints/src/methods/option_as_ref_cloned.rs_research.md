# Research: sources/rust-clippy/clippy_lints/src/methods/option_as_ref_cloned.rs

## Purpose
This file implements `OPTION_AS_REF_CLONED`, detecting `Option` chains such as `opt.as_ref().cloned()` and `opt.as_mut().cloned()` that can be written more directly as `opt.clone()`.

## Important APIs/Data Structures
The checker API is `pub(super) fn check(cx, cloned_ident_span, as_ref_method, as_ref_recv, as_ref_ident_span)`. It receives spans for both method identifiers so the suggestion can replace the full `as_ref().cloned` or `as_mut().cloned` method segment with `clone`. It uses `expr_ty(...).peel_refs().is_diag_item(cx, sym::Option)` to ensure the original receiver is an `Option`.

## Control Flow
The dispatcher calls the checker when `.cloned()` has a receiver that is `.as_ref()` or `.as_mut()`. The checker verifies the receiver before `as_ref`/`as_mut` is an `Option`, then emits a machine-applicable suggestion replacing from the `as_ref`/`as_mut` identifier span through the `cloned` identifier span with `clone`.

## Dependencies
Dependencies include `clippy_utils::diagnostics::span_lint_and_sugg`, `clippy_utils::res::MaybeDef`, `clippy_utils::sym`, rustc HIR expressions, `LateContext`, spans, symbols, and `super::OPTION_AS_REF_CLONED`.

## Integration Points
`mod.rs` invokes this checker from the `.cloned()` arm after `cloned_instead_of_copied`, using `method_call(recv)` to identify `.as_ref()` or `.as_mut()`. The central macro-expansion filtering and method-chain extraction provide reliable spans. The lint is adjacent to `option_as_ref_deref`, which handles mapping deref operations after `as_ref`.

## Risks
The suggestion assumes direct cloning of the `Option` has the same trait bounds and semantics as cloning the contained reference target through `.cloned()`, which holds for the intended `Option<&T>` and `Option<&mut T>` patterns. The type gate only checks that the pre-`as_ref` receiver is an `Option`; method resolution from the dispatcher shape is relied on for `.as_ref()`/`.as_mut()`. Span replacement must include method names but leave the receiver and final parentheses intact.

## Test/Build Signals
Tests should cover `Option<&T>.as_ref().cloned()`, `Option<&mut T>.as_mut().cloned()`, references to `Option`, non-Option types with similarly named methods, and formatting/whitespace around the chain. Expected UI should show `clone` as a machine-applicable replacement over the chained method segment. Build sensitivity is low aside from diagnostic item and span API changes.
