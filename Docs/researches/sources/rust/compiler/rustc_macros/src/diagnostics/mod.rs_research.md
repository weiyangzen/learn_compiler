# Research: sources/rust/compiler/rustc_macros/src/diagnostics/mod.rs

## Purpose

`diagnostics/mod.rs` is the public module coordinator for rustc diagnostic proc macros. It documents and dispatches `#[derive(Diagnostic)]`, `#[derive(Subdiagnostic)]`, and the `msg!` macro implementation.

## Important APIs and Data Structures

- Submodules: `diagnostic`, `diagnostic_builder`, `error`, `message`, `msg_macro`, `subdiagnostic`, and `utils`.
- `diagnostic_derive` wraps `DiagnosticDerive::new(s).into_tokens()`.
- `subdiagnostic_derive` wraps `SubdiagnosticDerive::new().into_tokens(s)`.
- `msg_macro` is re-exported for the crate root proc macro.

## Control Flow

The module receives a `synstructure::Structure` from the crate root derive declarations and delegates all implementation work to the appropriate derive generator. Its long comments explain the intended user-facing attribute patterns and examples but do not participate in runtime behavior.

## Dependencies

It depends on `proc_macro2::TokenStream`, `synstructure::Structure`, and the local diagnostic derive/subdiagnostic implementations.

## Integration Points

`rustc_macros::lib` calls `diagnostics::diagnostic_derive`, `diagnostics::subdiagnostic_derive`, and `diagnostics::msg_macro` from exported proc macros. Rustc developers rely on the documented examples as the source-level contract for derive usage.

## Risks

This module is small, but its documentation can drift from the actual syntax accepted by builders. Any renaming of submodules or entry points must stay synchronized with `lib.rs`.

## Test and Build Signals

Signals include successful expansion of `Diagnostic`, `Subdiagnostic`, and `msg!`, plus doc/comment consistency checks through UI tests that exercise the documented attribute forms.
