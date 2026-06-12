# Research: sources/rust/tests/ui/unpretty/bad-literal.rs

## Purpose

`sources/rust/tests/ui/unpretty/bad-literal.rs` is a rustc UI test focused on rustc unpretty/HIR/MIR/AST pretty-printing output stability. It provides negative diagnostic coverage for the source pattern named by `bad-literal.rs`. The file-level comments state the scenario as: In #100948 this caused an ICE with -Zunpretty=hir.

## Important APIs/Data Structures

Important declared items are `fn main`. Imports and external crate hooks are only the Rust prelude and local declarations are used. The source also exercises no special surface syntax beyond the listed items.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `fn main`. Inline `//~` annotations expect 1 diagnostic marker(s), binding the control-flow end state to specific compiler errors, warnings, notes, or help text.

## Dependencies

Edition directives: `edition: 2015`. Configuration directives: `compile-flags: -Zunpretty=hir`. The file is otherwise self-contained and relies on rustc UI harness semantics plus the Rust prelude.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/unpretty/bad-literal.rs`. Compiletest reads the directives (`compile-flags: -Zunpretty=hir`, `check-fail`, `edition: 2015`), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for rustc unpretty/HIR/MIR/AST pretty-printing output stability.

## Risks

Diagnostic wording, primary span selection, or suggestion applicability can drift and make the stderr expectations fail even when the semantic behavior is intentional.

## Test/Build Signals

Compiletest directives: `compile-flags: -Zunpretty=hir`, `check-fail`, `edition: 2015`. Inline diagnostic markers: error=1. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/unpretty/bad-literal.rs` or compile the file with the directive-equivalent flags; `//~` annotations are the main expected-output signal. The report was generated from this source file only and does not imply that the test was executed here.
