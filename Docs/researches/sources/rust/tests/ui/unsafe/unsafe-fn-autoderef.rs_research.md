# Research: sources/rust/tests/ui/unsafe/unsafe-fn-autoderef.rs

## Purpose

`sources/rust/tests/ui/unsafe/unsafe-fn-autoderef.rs` is a rustc UI test focused on unsafe operation checking, unsafe block diagnostics, and lints. It provides negative diagnostic coverage for the source pattern named by `unsafe-fn-autoderef.rs`. The file-level comments state the scenario as: Test that * ptrs do not autoderef. There is a deeper reason for prohibiting this, beyond making unsafe things annoying (which doesn't actually seem desirable to me). The deeper reason is that if you have a type like: enum foo = *foo; you end up with an infinite auto-deref chain, which is currently impossible (in all other cases, infinite auto-derefs are prohibited by various checks, such as that the enum is instantiable and so forth).

## Important APIs/Data Structures

Important declared items are `struct Rec`, `fn f`, `fn main`. Imports and external crate hooks are only the Rust prelude and local declarations are used. The source also exercises `unsafe operations`.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `struct Rec`, `fn f`, `fn main`. Inline `//~` annotations expect 1 diagnostic marker(s), binding the control-flow end state to specific compiler errors, warnings, notes, or help text.

## Dependencies

The file is otherwise self-contained and relies on rustc UI harness semantics plus the Rust prelude.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/unsafe/unsafe-fn-autoderef.rs`. Compiletest reads the directives (no explicit compiletest directives), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for unsafe operation checking, unsafe block diagnostics, and lints.

## Risks

Diagnostic wording, primary span selection, or suggestion applicability can drift and make the stderr expectations fail even when the semantic behavior is intentional. Unsafe operations and union field access must remain test-only patterns; changing them casually can introduce UB in run-pass tests or weaken the intended compiler diagnostic.

## Test/Build Signals

Compiletest directives: no explicit directives. Inline diagnostic markers: error=1. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/unsafe/unsafe-fn-autoderef.rs` or compile the file with the directive-equivalent flags; `//~` annotations are the main expected-output signal. The report was generated from this source file only and does not imply that the test was executed here.
