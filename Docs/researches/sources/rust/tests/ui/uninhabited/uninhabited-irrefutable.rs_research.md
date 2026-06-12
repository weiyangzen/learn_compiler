# Research: sources/rust/tests/ui/uninhabited/uninhabited-irrefutable.rs

## Purpose

`sources/rust/tests/ui/uninhabited/uninhabited-irrefutable.rs` is a rustc UI test focused on uninhabited type analysis, reachability, and pattern usefulness. It provides negative diagnostic coverage for the source pattern named by `uninhabited-irrefutable.rs`.

## Important APIs/Data Structures

Important declared items are `mod foo`, `struct SecretlyEmpty`, `struct NotSoSecretlyEmpty`, `struct NotSoSecretlyEmpty`, `enum Foo`, `fn main`. Imports and external crate hooks are only the Rust prelude and local declarations are used. The source also exercises no special surface syntax beyond the listed items.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `mod foo`, `struct SecretlyEmpty`, `struct NotSoSecretlyEmpty`, `struct NotSoSecretlyEmpty`, `enum Foo`, `fn main`. Inline `//~` annotations expect 9 diagnostic marker(s), binding the control-flow end state to specific compiler errors, warnings, notes, or help text.

## Dependencies

Configuration directives: `revisions: normal exhaustive_patterns`. Nightly feature gates appear in crate attributes: `never_type`. The file is otherwise self-contained and relies on rustc UI harness semantics plus the Rust prelude.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/uninhabited/uninhabited-irrefutable.rs`. Compiletest reads the directives (`revisions: normal exhaustive_patterns`), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for uninhabited type analysis, reachability, and pattern usefulness.

## Risks

Diagnostic wording, primary span selection, or suggestion applicability can drift and make the stderr expectations fail even when the semantic behavior is intentional.

## Test/Build Signals

Compiletest directives: `revisions: normal exhaustive_patterns`. Inline diagnostic markers: error=1, help=1, note=7. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/uninhabited/uninhabited-irrefutable.rs` or compile the file with the directive-equivalent flags; `//~` annotations are the main expected-output signal. The report was generated from this source file only and does not imply that the test was executed here.
