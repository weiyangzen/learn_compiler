# Research: sources/rust/tests/ui/ufcs/ufcs-explicit-self-bad.rs

## Purpose

`sources/rust/tests/ui/ufcs/ufcs-explicit-self-bad.rs` is a rustc UI test focused on UFCS path resolution and explicit receiver handling. It provides negative diagnostic coverage for the source pattern named by `ufcs-explicit-self-bad.rs`.

## Important APIs/Data Structures

Important declared items are `struct Foo`, `impl Foo`, `fn foo`, `struct Bar`, `fn foo`, `fn bar`, `trait SomeTrait`, `fn dummy1`, `fn dummy2`, `fn dummy3`, plus 4 more. Imports and external crate hooks are only the Rust prelude and local declarations are used. The source also exercises no special surface syntax beyond the listed items.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `struct Foo`, `impl Foo`, `fn foo`, `struct Bar`, `fn foo`, `fn bar`, plus 8 more. Inline `//~` annotations expect 17 diagnostic marker(s), binding the control-flow end state to specific compiler errors, warnings, notes, or help text.

## Dependencies

The file is otherwise self-contained and relies on rustc UI harness semantics plus the Rust prelude.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/ufcs/ufcs-explicit-self-bad.rs`. Compiletest reads the directives (`dont-require-annotations: NOTE`), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for UFCS path resolution and explicit receiver handling.

## Risks

Diagnostic wording, primary span selection, or suggestion applicability can drift and make the stderr expectations fail even when the semantic behavior is intentional.

## Test/Build Signals

Compiletest directives: `dont-require-annotations: NOTE`. Inline diagnostic markers: error=11, note=6. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/ufcs/ufcs-explicit-self-bad.rs` or compile the file with the directive-equivalent flags; `//~` annotations are the main expected-output signal. The report was generated from this source file only and does not imply that the test was executed here.
