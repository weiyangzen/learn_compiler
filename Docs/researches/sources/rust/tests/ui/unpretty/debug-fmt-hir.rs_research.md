# Research: sources/rust/tests/ui/unpretty/debug-fmt-hir.rs

## Purpose

`sources/rust/tests/ui/unpretty/debug-fmt-hir.rs` is a rustc UI test focused on rustc unpretty/HIR/MIR/AST pretty-printing output stability. It provides positive compile-pass coverage for the source pattern named by `debug-fmt-hir.rs`.

## Important APIs/Data Structures

Important declared items are `struct Bar`, `impl fmt::Debug for Bar`, `fn fmt`, `fn debug_struct_field2_finish`. Imports and external crate hooks are `std::fmt`. The source also exercises `trait objects`, `underscore lifetimes`.

## Control Flow

Compiletest drives the file as a crate-level compilation case; most behavior is exercised during parsing, resolution, type checking, borrow checking, or lowering. The visible item graph includes `struct Bar`, `impl fmt::Debug for Bar`, `fn fmt`, `fn debug_struct_field2_finish`. The expected end state is successful compilation without necessarily running the binary.

## Dependencies

Edition directives: `edition: 2015`. Configuration directives: `compile-flags: -Zunpretty=hir`. Source-level dependencies include `std::fmt`.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/unpretty/debug-fmt-hir.rs`. Compiletest reads the directives (`compile-flags: -Zunpretty=hir`, `check-pass`, `edition: 2015`), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for rustc unpretty/HIR/MIR/AST pretty-printing output stability.

## Risks

The main risk is losing the narrow regression shape: small syntax or type changes can turn the test into coverage for a different compiler path.

## Test/Build Signals

Compiletest directives: `compile-flags: -Zunpretty=hir`, `check-pass`, `edition: 2015`. Inline diagnostic markers: none. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/unpretty/debug-fmt-hir.rs` or compile the file with the directive-equivalent flags; success or stderr-baseline comparison is the main signal. The report was generated from this source file only and does not imply that the test was executed here.
