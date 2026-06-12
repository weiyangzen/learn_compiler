# Research: sources/rust/tests/ui/unpretty/unsafe-attr.rs

## Purpose

`sources/rust/tests/ui/unpretty/unsafe-attr.rs` is a rustc UI test focused on rustc unpretty/HIR/MIR/AST pretty-printing output stability. It provides positive compile-pass coverage for the source pattern named by `unsafe-attr.rs`.

## Important APIs/Data Structures

Important declared items are `fn foo`, `fn bar`, `fn zoo`. Imports and external crate hooks are only the Rust prelude and local declarations are used. The source also exercises `unsafe operations`, `extern items or ABI declarations`.

## Control Flow

Compiletest drives the file as a crate-level compilation case; most behavior is exercised during parsing, resolution, type checking, borrow checking, or lowering. The visible item graph includes `fn foo`, `fn bar`, `fn zoo`. The expected end state is successful compilation without necessarily running the binary.

## Dependencies

Configuration directives: `compile-flags: -Zunpretty=normal`. The file is otherwise self-contained and relies on rustc UI harness semantics plus the Rust prelude.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/unpretty/unsafe-attr.rs`. Compiletest reads the directives (`compile-flags: -Zunpretty=normal`, `check-pass`), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for rustc unpretty/HIR/MIR/AST pretty-printing output stability.

## Risks

Unsafe operations and union field access must remain test-only patterns; changing them casually can introduce UB in run-pass tests or weaken the intended compiler diagnostic.

## Test/Build Signals

Compiletest directives: `compile-flags: -Zunpretty=normal`, `check-pass`. Inline diagnostic markers: none. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/unpretty/unsafe-attr.rs` or compile the file with the directive-equivalent flags; success or stderr-baseline comparison is the main signal. The report was generated from this source file only and does not imply that the test was executed here.
