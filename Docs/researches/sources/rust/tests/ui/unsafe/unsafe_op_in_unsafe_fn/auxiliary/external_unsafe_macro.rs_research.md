# Research: sources/rust/tests/ui/unsafe/unsafe_op_in_unsafe_fn/auxiliary/external_unsafe_macro.rs

## Purpose

`sources/rust/tests/ui/unsafe/unsafe_op_in_unsafe_fn/auxiliary/external_unsafe_macro.rs` is a rustc UI test focused on unsafe operation checking, unsafe block diagnostics, and lints. It provides auxiliary crate or fixture coverage for the source pattern named by `external_unsafe_macro.rs`.

## Important APIs/Data Structures

Important declared items are `fn unsf`, `macro_rules! unsafe_macro`. Imports and external crate hooks are only the Rust prelude and local declarations are used. The source also exercises `unsafe operations`.

## Control Flow

Compiletest drives the file as a crate-level compilation case; most behavior is exercised during parsing, resolution, type checking, borrow checking, or lowering. The visible item graph includes `fn unsf`, `macro_rules! unsafe_macro`. The expected end state is governed by compiletest directives and stderr comparison for this UI test.

## Dependencies

The file is otherwise self-contained and relies on rustc UI harness semantics plus the Rust prelude.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/unsafe/unsafe_op_in_unsafe_fn/auxiliary/external_unsafe_macro.rs`. Compiletest reads the directives (no explicit compiletest directives), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for unsafe operation checking, unsafe block diagnostics, and lints.

## Risks

Unsafe operations and union field access must remain test-only patterns; changing them casually can introduce UB in run-pass tests or weaken the intended compiler diagnostic. Macro expansion can hide the original source span, so fixes must preserve diagnostics at the user-facing invocation site.

## Test/Build Signals

Compiletest directives: no explicit directives. Inline diagnostic markers: none. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/unsafe/unsafe_op_in_unsafe_fn/auxiliary/external_unsafe_macro.rs` or compile the file with the directive-equivalent flags; success or stderr-baseline comparison is the main signal. The report was generated from this source file only and does not imply that the test was executed here.
