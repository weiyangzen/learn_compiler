# Research: sources/rust/tests/ui/unpretty/unpretty-expr-fn-arg.rs

## Purpose

`sources/rust/tests/ui/unpretty/unpretty-expr-fn-arg.rs` is a rustc UI test focused on rustc unpretty/HIR/MIR/AST pretty-printing output stability. It provides positive compile-pass coverage for the source pattern named by `unpretty-expr-fn-arg.rs`. The file-level comments state the scenario as: Regression test for the ICE described in #82328. The pretty-printer for `-Zunpretty=hir,typed` would previously retrieve type-checking results when entering a body, which means that type information was not available for expressions occurring in function signatures, as in the `foo` example below, leading to an ICE.

## Important APIs/Data Structures

Important declared items are `fn main`, `fn foo`. Imports and external crate hooks are only the Rust prelude and local declarations are used. The source also exercises no special surface syntax beyond the listed items.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `fn main`, `fn foo`. The expected end state is successful compilation without necessarily running the binary.

## Dependencies

Edition directives: `edition: 2015`. Configuration directives: `compile-flags: -Zunpretty=hir,typed`. The file is otherwise self-contained and relies on rustc UI harness semantics plus the Rust prelude.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/unpretty/unpretty-expr-fn-arg.rs`. Compiletest reads the directives (`check-pass`, `compile-flags: -Zunpretty=hir,typed`, `edition: 2015`), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for rustc unpretty/HIR/MIR/AST pretty-printing output stability.

## Risks

The main risk is losing the narrow regression shape: small syntax or type changes can turn the test into coverage for a different compiler path.

## Test/Build Signals

Compiletest directives: `check-pass`, `compile-flags: -Zunpretty=hir,typed`, `edition: 2015`. Inline diagnostic markers: none. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/unpretty/unpretty-expr-fn-arg.rs` or compile the file with the directive-equivalent flags; success or stderr-baseline comparison is the main signal. The report was generated from this source file only and does not imply that the test was executed here.
