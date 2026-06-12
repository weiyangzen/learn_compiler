# Research: sources/rust/tests/ui/typeck/question-mark-operator-suggestion-span.rs

## Purpose

`sources/rust/tests/ui/typeck/question-mark-operator-suggestion-span.rs` is a rustc UI test focused on type checking and diagnostic recovery with suggestion span validation. It provides negative diagnostic coverage for the source pattern named by `question-mark-operator-suggestion-span.rs`. The file-level comments state the scenario as: Check that we don't construct a span for `?` suggestions that point into non-local macros like into the stdlib where the user has no control over. FIXME(jieyouxu): this test is currently NOT run-rustfix because there are conflicting MaybeIncorrect suggestions: 1. adding `return ... ;`, and 2. adding `?`. When rustfix puts those together, the fixed file now contains uncompilable code.

## Important APIs/Data Structures

Important declared items are `fn bug_report`. Imports and external crate hooks are only the Rust prelude and local declarations are used. The source also exercises no special surface syntax beyond the listed items.

## Control Flow

Compiletest drives the file as a crate-level compilation case; most behavior is exercised during parsing, resolution, type checking, borrow checking, or lowering. The visible item graph includes `fn bug_report`. Inline `//~` annotations expect 1 diagnostic marker(s), binding the control-flow end state to specific compiler errors, warnings, notes, or help text.

## Dependencies

The file is otherwise self-contained and relies on rustc UI harness semantics plus the Rust prelude.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/typeck/question-mark-operator-suggestion-span.rs`. Compiletest reads the directives (no explicit compiletest directives), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for type checking and diagnostic recovery with suggestion span validation.

## Risks

Diagnostic wording, primary span selection, or suggestion applicability can drift and make the stderr expectations fail even when the semantic behavior is intentional. Macro expansion can hide the original source span, so fixes must preserve diagnostics at the user-facing invocation site.

## Test/Build Signals

Compiletest directives: no explicit directives. Inline diagnostic markers: error=1. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/typeck/question-mark-operator-suggestion-span.rs` or compile the file with the directive-equivalent flags; `//~` annotations are the main expected-output signal. The report was generated from this source file only and does not imply that the test was executed here.
