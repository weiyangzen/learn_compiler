# Research: sources/rust/tests/ui/typeck/typeck-unsafe-always-share.rs

## Purpose

`sources/rust/tests/ui/typeck/typeck-unsafe-always-share.rs` is a rustc UI test focused on type checking and diagnostic recovery. It provides negative diagnostic coverage for the source pattern named by `typeck-unsafe-always-share.rs`. The file-level comments state the scenario as: Verify that UnsafeCell is *always* !Sync regardless if `T` is sync.

## Important APIs/Data Structures

Important declared items are `struct MySync`, `struct NoSync`, `impl !Sync for NoSync {}`, `fn test`, `fn main`. Imports and external crate hooks are `std::cell::UnsafeCell`, `std::marker::Sync`. The source also exercises no special surface syntax beyond the listed items.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `struct MySync`, `struct NoSync`, `impl !Sync for NoSync {}`, `fn test`, `fn main`. Inline `//~` annotations expect 4 diagnostic marker(s), binding the control-flow end state to specific compiler errors, warnings, notes, or help text.

## Dependencies

Source-level dependencies include `std::cell::UnsafeCell`, `std::marker::Sync`. Nightly feature gates appear in crate attributes: `negative_impls`.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/typeck/typeck-unsafe-always-share.rs`. Compiletest reads the directives (no explicit compiletest directives), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for type checking and diagnostic recovery.

## Risks

Diagnostic wording, primary span selection, or suggestion applicability can drift and make the stderr expectations fail even when the semantic behavior is intentional.

## Test/Build Signals

Compiletest directives: no explicit directives. Inline diagnostic markers: error=4. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/typeck/typeck-unsafe-always-share.rs` or compile the file with the directive-equivalent flags; `//~` annotations are the main expected-output signal. The report was generated from this source file only and does not imply that the test was executed here.
