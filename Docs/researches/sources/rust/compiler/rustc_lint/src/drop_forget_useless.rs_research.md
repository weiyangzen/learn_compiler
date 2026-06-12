# Research: sources/rust/compiler/rustc_lint/src/drop_forget_useless.rs

## Purpose

`drop_forget_useless.rs` implements lints for calls to `std::mem::drop` or `std::mem::forget` that have no useful effect or are misleading: references, `Copy` values, and `ManuallyDrop` values.

## Important APIs/Data Structures

The file declares `DROPPING_REFERENCES`, `FORGETTING_REFERENCES`, `DROPPING_COPY_TYPES`, `FORGETTING_COPY_TYPES`, and `UNDROPPED_MANUALLY_DROPS`. The pass is `DropForgetUseless`. Diagnostics use `DropRefDiag`, `ForgetRefDiag`, `DropCopyDiag`, `ForgetCopyDiag`, `UndroppedManuallyDropsDiag`, and suggestion helpers from `crate::lints`.

## Control Flow

`check_expr` matches one-argument call expressions, resolves the callee, and checks the callee diagnostic name for `mem_drop` or `mem_forget`. It computes the argument type, whether it is `Copy`, and whether `drop` appears as a single arm body around a side-effecting call. It then emits the relevant lint for reference arguments, copy arguments, or `ManuallyDrop` arguments. For statement-position calls, it tries to build a `let _ = ...` replacement span.

## Dependencies

The pass depends on HIR call expressions, typeck results, diagnostic names attached to library functions, `LateContext::type_is_copy_modulo_regions`, parent-node inspection, `Expr::can_have_side_effects`, and ADT metadata for `ManuallyDrop`.

## Integration Points

The lints integrate with standard library diagnostic items for `drop`, `forget`, and `ManuallyDrop`. Suggestion behavior interacts with source spans and statement context so rustfix can rewrite simple cases.

## Risks

The single-call-in-match-arm exemption encodes an idiom where dropping a side-effecting return value is accepted; changes could regress existing code. The lint must distinguish no-op drops from intentional sequencing and must avoid suggesting rewrites when spans are unavailable or macro-generated.

## Test/Build Signals

Tests should cover `drop` and `forget` on references, `Copy` values, non-`Copy` values, `ManuallyDrop`, expression versus statement context, macro spans, and match-arm side-effect exemptions.
