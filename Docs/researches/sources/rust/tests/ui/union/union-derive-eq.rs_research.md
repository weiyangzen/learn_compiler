# Research: sources/rust/tests/ui/union/union-derive-eq.rs

## Purpose

`sources/rust/tests/ui/union/union-derive-eq.rs` is a rustc UI test focused on union type layout, field access, derive behavior, and unsafe semantics. It provides negative diagnostic coverage for the source pattern named by `union-derive-eq.rs`.

## Important APIs/Data Structures

Important declared items are `union U1`, `impl PartialEq for U1`, `fn eq`, `struct PartialEqNotEq`, `union U2`, `impl PartialEq for U2`, `fn eq`, `fn main`. Imports and external crate hooks are only the Rust prelude and local declarations are used. The source also exercises `union declarations`.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `union U1`, `impl PartialEq for U1`, `fn eq`, `struct PartialEqNotEq`, `union U2`, `impl PartialEq for U2`, plus 2 more. Inline `//~` annotations expect 1 diagnostic marker(s), binding the control-flow end state to specific compiler errors, warnings, notes, or help text.

## Dependencies

Configuration directives: `revisions: current next`. The file is otherwise self-contained and relies on rustc UI harness semantics plus the Rust prelude.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/union/union-derive-eq.rs`. Compiletest reads the directives (`revisions: current next`, `[next] compile-flags: -Znext-solver`, `ignore-compare-mode-next-solver (explicit revisions)`), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for union type layout, field access, derive behavior, and unsafe semantics.

## Risks

Diagnostic wording, primary span selection, or suggestion applicability can drift and make the stderr expectations fail even when the semantic behavior is intentional. Unsafe operations and union field access must remain test-only patterns; changing them casually can introduce UB in run-pass tests or weaken the intended compiler diagnostic.

## Test/Build Signals

Compiletest directives: `revisions: current next`, `[next] compile-flags: -Znext-solver`, `ignore-compare-mode-next-solver (explicit revisions)`. Inline diagnostic markers: error=1. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/union/union-derive-eq.rs` or compile the file with the directive-equivalent flags; `//~` annotations are the main expected-output signal. The report was generated from this source file only and does not imply that the test was executed here.
