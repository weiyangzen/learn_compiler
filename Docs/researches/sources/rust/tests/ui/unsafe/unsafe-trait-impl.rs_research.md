# Research: sources/rust/tests/ui/unsafe/unsafe-trait-impl.rs

## Purpose

`sources/rust/tests/ui/unsafe/unsafe-trait-impl.rs` is a rustc UI test focused on unsafe operation checking, unsafe block diagnostics, and lints. It provides negative diagnostic coverage for the source pattern named by `unsafe-trait-impl.rs`. The file-level comments state the scenario as: Check that safe fns are not a subtype of unsafe fns.

## Important APIs/Data Structures

Important declared items are `trait Foo`, `fn len`, `impl Foo for u32`, `fn len`, `fn main`. Imports and external crate hooks are only the Rust prelude and local declarations are used. The source also exercises `unsafe operations`.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `trait Foo`, `fn len`, `impl Foo for u32`, `fn len`, `fn main`. Inline `//~` annotations expect 3 diagnostic marker(s), binding the control-flow end state to specific compiler errors, warnings, notes, or help text.

## Dependencies

The file is otherwise self-contained and relies on rustc UI harness semantics plus the Rust prelude.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/unsafe/unsafe-trait-impl.rs`. Compiletest reads the directives (`dont-require-annotations: NOTE`), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for unsafe operation checking, unsafe block diagnostics, and lints.

## Risks

Diagnostic wording, primary span selection, or suggestion applicability can drift and make the stderr expectations fail even when the semantic behavior is intentional. Unsafe operations and union field access must remain test-only patterns; changing them casually can introduce UB in run-pass tests or weaken the intended compiler diagnostic.

## Test/Build Signals

Compiletest directives: `dont-require-annotations: NOTE`. Inline diagnostic markers: error=1, note=2. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/unsafe/unsafe-trait-impl.rs` or compile the file with the directive-equivalent flags; `//~` annotations are the main expected-output signal. The report was generated from this source file only and does not imply that the test was executed here.
