# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/handlers/invalid_cast.rs

## Purpose
This file renders illegal cast diagnostics, including general invalid casts and casts to unsized types.

## Important APIs/Data Structures
`invalid_cast` consumes `hir::InvalidCast` and maps `hir::CastError` variants to rustc error codes and messages. `cast_to_unsized` consumes `hir::CastToUnsized`. The local `format_ty!` macro formats HIR types with closure IDs.

## Control Flow
`invalid_cast` computes the expression display range, matches the cast error, formats source and target types as needed, and emits a stable diagnostic. `cast_to_unsized` separately emits `E0620` for unsized target casts.

## Dependencies
It depends on `hir::{CastError, ClosureStyle, HirDisplay}`, `DiagnosticsContext`, and crate diagnostic types.

## Integration Points
HIR performs cast classification. This renderer mirrors rustc error-code distinctions such as `E0054`, `E0604`, `E0605`, `E0606`, `E0607`, `E0804`, and `E0620`.

## Risks
The match is tightly coupled to HIR's `CastError` enum. Some pointer-kind errors are commented out, so future HIR variants or rustc parity changes may require updates. Type display with closure IDs improves disambiguation but can produce verbose messages.

## Test/Build Signals
Tests cover bool casts, char casts, function-pointer casts, unit casts, slice/unsized casts, legal numeric and pointer casts, dyn-tail normalization, enum numeric casts, and multiple pointer/object regressions.
