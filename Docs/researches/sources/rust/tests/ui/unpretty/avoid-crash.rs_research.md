# Research: sources/rust/tests/ui/unpretty/avoid-crash.rs

## Purpose

`sources/rust/tests/ui/unpretty/avoid-crash.rs` is a rustc UI test focused on rustc unpretty/HIR/MIR/AST pretty-printing output stability. It provides negative diagnostic coverage for the source pattern named by `avoid-crash.rs`.

## Important APIs/Data Structures

Important declared items are `fn main`. Imports and external crate hooks are only the Rust prelude and local declarations are used. The source also exercises no special surface syntax beyond the listed items.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `fn main`. The expected end state is governed by compiletest directives and stderr comparison for this UI test.

## Dependencies

Configuration directives: `compile-flags: -o. -Zunpretty=ast-tree`. The file is otherwise self-contained and relies on rustc UI harness semantics plus the Rust prelude.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/unpretty/avoid-crash.rs`. Compiletest reads the directives (`normalize-stderr: "error `.*`" -> "$$ERROR_MESSAGE"`, `compile-flags: -o. -Zunpretty=ast-tree`), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for rustc unpretty/HIR/MIR/AST pretty-printing output stability.

## Risks

The main risk is losing the narrow regression shape: small syntax or type changes can turn the test into coverage for a different compiler path.

## Test/Build Signals

Compiletest directives: `normalize-stderr: "error `.*`" -> "$$ERROR_MESSAGE"`, `compile-flags: -o. -Zunpretty=ast-tree`. Inline diagnostic markers: none. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/unpretty/avoid-crash.rs` or compile the file with the directive-equivalent flags; success or stderr-baseline comparison is the main signal. The report was generated from this source file only and does not imply that the test was executed here.
