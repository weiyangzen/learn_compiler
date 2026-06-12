# Research: sources/rust/tests/ui/typeck/suggestions/suggest-arg-comma-delete-ice.rs

## Purpose

`sources/rust/tests/ui/typeck/suggestions/suggest-arg-comma-delete-ice.rs` is a rustc UI test focused on type checking and diagnostic recovery with suggestion span validation. It provides negative diagnostic coverage for the source pattern named by `suggest-arg-comma-delete-ice.rs`. The file-level comments state the scenario as: ! Previously, we tried to remove extra arg commas when providing extra arg removal suggestions. ! One of the edge cases is having to account for an arg that has a closing delimiter `)` ! following it. However, the previous suggestion code assumed that the delimiter is in fact ! exactly the 1-byte `)` character. This assumption was proven incorrect, because we recover ! from Unicode-confusable delimiters in the parser, which means that the ending delimiter could be ! a multi-byte codepoint that looks *like* a `)`. Subtracing 1 byte could land us in the middle of ! a codepoint, triggering a codepoint boundary assertion. ! ! issue: rust-lang/rust#128717

## Important APIs/Data Structures

Important declared items are `fn main`. Imports and external crate hooks are only the Rust prelude and local declarations are used. The source also exercises no special surface syntax beyond the listed items.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `fn main`. Inline `//~` annotations expect 3 diagnostic marker(s), binding the control-flow end state to specific compiler errors, warnings, notes, or help text.

## Dependencies

The file is otherwise self-contained and relies on rustc UI harness semantics plus the Rust prelude.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/typeck/suggestions/suggest-arg-comma-delete-ice.rs`. Compiletest reads the directives (no explicit compiletest directives), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for type checking and diagnostic recovery with suggestion span validation.

## Risks

Diagnostic wording, primary span selection, or suggestion applicability can drift and make the stderr expectations fail even when the semantic behavior is intentional.

## Test/Build Signals

Compiletest directives: no explicit directives. Inline diagnostic markers: error=3. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/typeck/suggestions/suggest-arg-comma-delete-ice.rs` or compile the file with the directive-equivalent flags; `//~` annotations are the main expected-output signal. The report was generated from this source file only and does not imply that the test was executed here.
