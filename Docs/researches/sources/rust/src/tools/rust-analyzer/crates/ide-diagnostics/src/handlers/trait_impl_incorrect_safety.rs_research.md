# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/handlers/trait_impl_incorrect_safety.rs

## Purpose
This handler diagnoses mismatch between an impl's `unsafe` marker and the safety of the implemented trait.

## Important APIs/data structures
It consumes `hir::TraitImplIncorrectSafety`, uses `InFile<ast::Impl>`, `adjusted_display_range`, and emits `DiagnosticCode::Ra("trait-impl-incorrect-safety", Severity::Error)`.

## Control flow
The handler chooses one of two messages based on `d.should_be_safe`: `unsafe impl for safe trait` or `impl for unsafe trait needs to be unsafe`. The display range covers `unsafe impl` when an unsafe marker should be removed, or just the `impl` token when `unsafe` is missing.

## Dependencies
The handler depends on upstream HIR safety analysis, syntax access to `unsafe` and `impl` tokens, and diagnostic range adjustment through the context.

## Integration points
It emits a rust-analyzer-specific error, not a rustc code, but it is marked stable and flows through the same diagnostics registry.

## Risks
No fix is offered, so users must manually add or remove `unsafe`. Range selection has to handle malformed impl syntax where either token may be missing.

## Test/build signals
Tests cover safe and unsafe traits, `Drop`/`may_dangle` behavior, generic and lifetime cases, and accepted impl forms.
