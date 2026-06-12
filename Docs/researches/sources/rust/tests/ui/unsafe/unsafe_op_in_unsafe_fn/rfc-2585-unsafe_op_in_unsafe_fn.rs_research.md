# Research: sources/rust/tests/ui/unsafe/unsafe_op_in_unsafe_fn/rfc-2585-unsafe_op_in_unsafe_fn.rs

## Purpose

`sources/rust/tests/ui/unsafe/unsafe_op_in_unsafe_fn/rfc-2585-unsafe_op_in_unsafe_fn.rs` is a rustc UI test focused on unsafe operation checking, unsafe block diagnostics, and lints. It provides negative diagnostic coverage for a named regression for the source pattern named by `rfc-2585-unsafe_op_in_unsafe_fn.rs`. The file-level comments state the scenario as: Check that `unsafe_op_in_unsafe_fn` works starting from the `warn` level.

## Important APIs/Data Structures

Important declared items are `fn unsf`, `const PTR`, `static mut`, `fn deny_level`, `fn warning_level`, `fn explicit_block`, `fn two_explicit_blocks`, `fn allow_level`, `fn nested_allow_level`, `fn main`. Imports and external crate hooks are only the Rust prelude and local declarations are used. The source also exercises `unsafe operations`.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `fn unsf`, `const PTR`, `static mut`, `fn deny_level`, `fn warning_level`, `fn explicit_block`, plus 4 more. 7 explicit unsafe block(s) mark operations whose checking is part of the scenario. Inline `//~` annotations expect 11 diagnostic marker(s), binding the control-flow end state to specific compiler errors, warnings, notes, or help text.

## Dependencies

The file is otherwise self-contained and relies on rustc UI harness semantics plus the Rust prelude.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/unsafe/unsafe_op_in_unsafe_fn/rfc-2585-unsafe_op_in_unsafe_fn.rs`. Compiletest reads the directives (no explicit compiletest directives), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for unsafe operation checking, unsafe block diagnostics, and lints.

## Risks

Diagnostic wording, primary span selection, or suggestion applicability can drift and make the stderr expectations fail even when the semantic behavior is intentional. Unsafe operations and union field access must remain test-only patterns; changing them casually can introduce UB in run-pass tests or weaken the intended compiler diagnostic.

## Test/Build Signals

Compiletest directives: no explicit directives. Inline diagnostic markers: error=11. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/unsafe/unsafe_op_in_unsafe_fn/rfc-2585-unsafe_op_in_unsafe_fn.rs` or compile the file with the directive-equivalent flags; `//~` annotations are the main expected-output signal. The report was generated from this source file only and does not imply that the test was executed here.
