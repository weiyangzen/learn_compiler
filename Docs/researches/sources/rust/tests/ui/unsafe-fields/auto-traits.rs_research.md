# Research: sources/rust/tests/ui/unsafe-fields/auto-traits.rs

## Purpose

`sources/rust/tests/ui/unsafe-fields/auto-traits.rs` is a rustc UI test focused on unsafe fields syntax, privacy, auto traits, and codegen checks. It provides negative diagnostic coverage for the source pattern named by `auto-traits.rs`.

## Important APIs/Data Structures

Important declared items are `enum UnsafeEnum`, `fn impl_safe_auto`, `fn impl_unsafe_auto`, `fn tests`. Imports and external crate hooks are only the Rust prelude and local declarations are used. The source also exercises `unsafe operations`.

## Control Flow

The test harness discovers the annotated test functions and runs them after compilation. The visible item graph includes `enum UnsafeEnum`, `fn impl_safe_auto`, `fn impl_unsafe_auto`, `fn tests`. Inline `//~` annotations expect 1 diagnostic marker(s), binding the control-flow end state to specific compiler errors, warnings, notes, or help text.

## Dependencies

Configuration directives: `compile-flags: --crate-type=lib`, `revisions: current next`. Nightly feature gates appear in crate attributes: `auto_traits`, `unsafe_fields`. The file is otherwise self-contained and relies on rustc UI harness semantics plus the Rust prelude.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/unsafe-fields/auto-traits.rs`. Compiletest reads the directives (`compile-flags: --crate-type=lib`, `revisions: current next`, `[next] compile-flags: -Znext-solver`), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for unsafe fields syntax, privacy, auto traits, and codegen checks.

## Risks

Diagnostic wording, primary span selection, or suggestion applicability can drift and make the stderr expectations fail even when the semantic behavior is intentional. Unsafe operations and union field access must remain test-only patterns; changing them casually can introduce UB in run-pass tests or weaken the intended compiler diagnostic.

## Test/Build Signals

Compiletest directives: `compile-flags: --crate-type=lib`, `revisions: current next`, `[next] compile-flags: -Znext-solver`. Inline diagnostic markers: error=1. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/unsafe-fields/auto-traits.rs` or compile the file with the directive-equivalent flags; `//~` annotations are the main expected-output signal. The report was generated from this source file only and does not imply that the test was executed here.
