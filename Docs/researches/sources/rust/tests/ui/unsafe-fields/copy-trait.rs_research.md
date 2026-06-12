# Research: sources/rust/tests/ui/unsafe-fields/copy-trait.rs

## Purpose

`sources/rust/tests/ui/unsafe-fields/copy-trait.rs` is a rustc UI test focused on unsafe fields syntax, privacy, auto traits, and codegen checks. It provides negative diagnostic coverage for the source pattern named by `copy-trait.rs`.

## Important APIs/Data Structures

Important declared items are `mod good_safe_impl`, `enum SafeEnum`, `impl Copy for SafeEnum {}`, `mod bad_safe_impl`, `enum UnsafeEnum`, `impl Copy for UnsafeEnum {}`, `mod good_unsafe_impl`, `enum UnsafeEnum`, `unsafe impl Copy for UnsafeEnum {}`, `mod bad_unsafe_impl`, plus 2 more. Imports and external crate hooks are only the Rust prelude and local declarations are used. The source also exercises `unsafe operations`.

## Control Flow

Compiletest drives the file as a crate-level compilation case; most behavior is exercised during parsing, resolution, type checking, borrow checking, or lowering. The visible item graph includes `mod good_safe_impl`, `enum SafeEnum`, `impl Copy for SafeEnum {}`, `mod bad_safe_impl`, `enum UnsafeEnum`, `impl Copy for UnsafeEnum {}`, plus 6 more. Inline `//~` annotations expect 2 diagnostic marker(s), binding the control-flow end state to specific compiler errors, warnings, notes, or help text.

## Dependencies

Configuration directives: `compile-flags: --crate-type=lib`. Nightly feature gates appear in crate attributes: `unsafe_fields`. The file is otherwise self-contained and relies on rustc UI harness semantics plus the Rust prelude.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/unsafe-fields/copy-trait.rs`. Compiletest reads the directives (`compile-flags: --crate-type=lib`), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for unsafe fields syntax, privacy, auto traits, and codegen checks.

## Risks

Diagnostic wording, primary span selection, or suggestion applicability can drift and make the stderr expectations fail even when the semantic behavior is intentional. Unsafe operations and union field access must remain test-only patterns; changing them casually can introduce UB in run-pass tests or weaken the intended compiler diagnostic.

## Test/Build Signals

Compiletest directives: `compile-flags: --crate-type=lib`. Inline diagnostic markers: error=2. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/unsafe-fields/copy-trait.rs` or compile the file with the directive-equivalent flags; `//~` annotations are the main expected-output signal. The report was generated from this source file only and does not imply that the test was executed here.
