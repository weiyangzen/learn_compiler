# Research: sources/rust/compiler/rustc_borrowck/src/session_diagnostics.rs

## Purpose

`session_diagnostics.rs` declares structured diagnostics and subdiagnostics used by borrow checking. It maps borrowck errors, notes, labels, and suggestions onto rustc's diagnostic derive infrastructure, including move errors, lifetime errors, closure/coroutine capture diagnostics, opaque lifetime mismatches, SIMD intrinsic constraints, and Rust 2024 tail expression drop-order warnings.

## Important APIs and Data Structures

- Diagnostic structs include `MoveUnsized`, `HigherRankedLifetimeError`, `HigherRankedSubtypeError`, `GenericDoesNotLiveLongEnough`, `VarNeedNotMut`, `FnMutError`, `LifetimeOutliveErr`, `MoveBorrow`, `LifetimeMismatchOpaqueParam`, `SimdIntrinsicArgConst`, and `TailExprDropOrder`.
- Subdiagnostic enums include `HigherRankedErrorCause`, `VarHereDenote`, `FnMutReturnTypeErr`, `LifetimeReturnCategoryErr`, `RequireStaticErr`, capture-related labels/notes/suggestions, `OnClosureNote`, and `TypeNoCopy`.
- Most types are annotated with `#[derive(Diagnostic)]` or `#[derive(Subdiagnostic)]`; `TailExprDropOrder` manually implements `Diagnostic`.

## Control Flow

Most diagnostics are declarative: callers construct a typed diagnostic value with spans and formatted fields, and rustc macros generate emission behavior from `#[diag]`, `#[label]`, `#[note]`, and `#[suggestion]` attributes. `TailExprDropOrder` is imperative because it accepts a callback to add extra diagnostic content before returning the final `Diag`.

## Dependencies

This file depends on `rustc_errors` diagnostic codes and types, diagnostic derive macros, `Ty`, `GenericArg`, `Span`, `MultiSpan`, `Level`, and borrowck's `RegionName`.

## Integration Points

Borrowck diagnostics modules instantiate these types when reporting region errors, move/borrow conflicts, mutability suggestions, closure/coroutine capture causes, opaque type lifetime mismatch errors, and edition-related tail expression drop-order changes. `opaque_types/mod.rs` specifically constructs `LifetimeMismatchOpaqueParam`.

## Risks

Diagnostic field names and fluent message keys must match the translation strings expected by rustc's diagnostic infrastructure. Suggestion applicability must remain conservative; marking incorrect edits machine-applicable can break automated fixes. Span assignment affects primary labels and secondary context. Manual diagnostics like `TailExprDropOrder` must keep callback behavior compatible with diagnostic emission lifetimes.

## Test and Build Signals

Signals include successful compilation of diagnostic derives, UI test stderr stability for borrowck errors, correct machine-applicable `mut` removal suggestions, expected closure/coroutine capture labels, opaque lifetime mismatch messages, and edition diagnostics for tail expression drop order.
