# Research: sources/rust/tests/ui/unpretty/struct-exprs-tuple-call-pretty-printing.rs

## Purpose

`sources/rust/tests/ui/unpretty/struct-exprs-tuple-call-pretty-printing.rs` is a rustc UI test focused on rustc unpretty/HIR/MIR/AST pretty-printing output stability. It provides positive compile-pass coverage for the source pattern named by `struct-exprs-tuple-call-pretty-printing.rs`.

## Important APIs/Data Structures

Important declared items are `struct Point`, `struct Point3`, `struct Point1`, `struct Point2`, `fn with_point`, `fn with_point1`, `fn with_point2`, `fn with_point3`, `fn test`, `fn main`. Imports and external crate hooks are `std::marker::ConstParamTy`. The source also exercises no special surface syntax beyond the listed items.

## Control Flow

Execution or checking enters through `main` when compiletest builds the crate as a binary. The visible item graph includes `struct Point`, `struct Point3`, `struct Point1`, `struct Point2`, `fn with_point`, `fn with_point1`, plus 4 more. The expected end state is successful compilation without necessarily running the binary.

## Dependencies

Configuration directives: `compile-flags: -Zunpretty=hir`. Source-level dependencies include `std::marker::ConstParamTy`. Nightly feature gates appear in crate attributes: `min_generic_const_args, adt_const_params`.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/unpretty/struct-exprs-tuple-call-pretty-printing.rs`. Compiletest reads the directives (`compile-flags: -Zunpretty=hir`, `check-pass`), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for rustc unpretty/HIR/MIR/AST pretty-printing output stability.

## Risks

The main risk is losing the narrow regression shape: small syntax or type changes can turn the test into coverage for a different compiler path.

## Test/Build Signals

Compiletest directives: `compile-flags: -Zunpretty=hir`, `check-pass`. Inline diagnostic markers: none. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/unpretty/struct-exprs-tuple-call-pretty-printing.rs` or compile the file with the directive-equivalent flags; success or stderr-baseline comparison is the main signal. The report was generated from this source file only and does not imply that the test was executed here.
