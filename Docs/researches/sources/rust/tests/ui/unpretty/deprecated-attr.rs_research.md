# Research: sources/rust/tests/ui/unpretty/deprecated-attr.rs

## Purpose

`sources/rust/tests/ui/unpretty/deprecated-attr.rs` is a rustc UI test focused on rustc unpretty/HIR/MIR/AST pretty-printing output stability. It provides positive compile-pass coverage for the source pattern named by `deprecated-attr.rs`. The file-level comments state the scenario as: Attribute is ignored here (with a warning), but still preserved in HIR

## Important APIs/Data Structures

Important declared items are `struct PlainDeprecated`, `struct DirectNote`, `struct ExplicitNote`, `struct SinceAndNote`, `struct FlippedOrder`, `fn f`. Imports and external crate hooks are only the Rust prelude and local declarations are used. The source also exercises no special surface syntax beyond the listed items.

## Control Flow

Compiletest drives the file as a crate-level compilation case; most behavior is exercised during parsing, resolution, type checking, borrow checking, or lowering. The visible item graph includes `struct PlainDeprecated`, `struct DirectNote`, `struct ExplicitNote`, `struct SinceAndNote`, `struct FlippedOrder`, `fn f`. The expected end state is successful compilation without necessarily running the binary.

## Dependencies

Edition directives: `edition: 2015`. Configuration directives: `compile-flags: -Zunpretty=hir`. The file is otherwise self-contained and relies on rustc UI harness semantics plus the Rust prelude.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/unpretty/deprecated-attr.rs`. Compiletest reads the directives (`compile-flags: -Zunpretty=hir`, `check-pass`, `edition: 2015`), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for rustc unpretty/HIR/MIR/AST pretty-printing output stability.

## Risks

The main risk is losing the narrow regression shape: small syntax or type changes can turn the test into coverage for a different compiler path.

## Test/Build Signals

Compiletest directives: `compile-flags: -Zunpretty=hir`, `check-pass`, `edition: 2015`. Inline diagnostic markers: none. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/unpretty/deprecated-attr.rs` or compile the file with the directive-equivalent flags; success or stderr-baseline comparison is the main signal. The report was generated from this source file only and does not imply that the test was executed here.
