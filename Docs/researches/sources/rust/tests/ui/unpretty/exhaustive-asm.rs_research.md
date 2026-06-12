# Research: sources/rust/tests/ui/unpretty/exhaustive-asm.rs

## Purpose

`sources/rust/tests/ui/unpretty/exhaustive-asm.rs` is a rustc UI test focused on rustc unpretty/HIR/MIR/AST pretty-printing output stability. It provides positive compile-pass coverage for the source pattern named by `exhaustive-asm.rs`. The file-level comments state the scenario as: asm parts of exhaustive.rs. Separate because we only run this on x86_64.

## Important APIs/Data Structures

Important declared items are `mod expressions`, `fn expr_inline_asm`, `mod items`, `mod item_global_asm`. Imports and external crate hooks are only the Rust prelude and local declarations are used. The source also exercises `inline assembly`.

## Control Flow

Compiletest drives the file as a crate-level compilation case; most behavior is exercised during parsing, resolution, type checking, borrow checking, or lowering. The visible item graph includes `mod expressions`, `fn expr_inline_asm`, `mod items`, `mod item_global_asm`. The expected end state is successful compilation without necessarily running the binary.

## Dependencies

Edition directives: `edition:2024`. Configuration directives: `revisions: expanded hir`. The file is otherwise self-contained and relies on rustc UI harness semantics plus the Rust prelude.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/unpretty/exhaustive-asm.rs`. Compiletest reads the directives (`revisions: expanded hir`, `[expanded]compile-flags: -Zunpretty=expanded`, `[expanded]check-pass`, `[hir]compile-flags: -Zunpretty=hir`, `[hir]check-pass`, `edition:2024`, `only-x86_64`), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for rustc unpretty/HIR/MIR/AST pretty-printing output stability.

## Risks

The main risk is losing the narrow regression shape: small syntax or type changes can turn the test into coverage for a different compiler path.

## Test/Build Signals

Compiletest directives: `revisions: expanded hir`, `[expanded]compile-flags: -Zunpretty=expanded`, `[expanded]check-pass`, `[hir]compile-flags: -Zunpretty=hir`, `[hir]check-pass`, `edition:2024`, `only-x86_64`. Inline diagnostic markers: none. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/unpretty/exhaustive-asm.rs` or compile the file with the directive-equivalent flags; success or stderr-baseline comparison is the main signal. The report was generated from this source file only and does not imply that the test was executed here.
