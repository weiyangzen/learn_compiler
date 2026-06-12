# Research: sources/rust/tests/ui/unpretty/exhaustive.rs

## Purpose

`sources/rust/tests/ui/unpretty/exhaustive.rs` is a rustc UI test focused on rustc unpretty/HIR/MIR/AST pretty-printing output stability. It provides positive compile-pass coverage for the source pattern named by `exhaustive.rs`. The file-level comments state the scenario as: Note: the HIR revision includes a `.stderr` file because there are some errors that only occur once we get past the AST.

## Important APIs/Data Structures

Important declared items are `mod prelude`, `type T`, `trait Trait`, `const CONST`, `mod attributes`, `struct Struct`, `mod expressions`, `fn expr_array`, `fn expr_const_block`, `fn expr_call`, plus 149 more. Imports and external crate hooks are `std::prelude::rust_2024::*`, `self::prelude::*`, `extern crate core`, `extern crate self`, `crate::{expressions, items::item_use}`, `core::*`. The source also exercises `trait objects`, ``impl Trait``, ``Deref`/`DerefMut``, `union declarations`, `unsafe operations`, `extern items or ABI declarations`, ``?Sized` bounds`, ``Sized` bounds`.

## Control Flow

Compiletest drives the file as a crate-level compilation case; most behavior is exercised during parsing, resolution, type checking, borrow checking, or lowering. The visible item graph includes `mod prelude`, `type T`, `trait Trait`, `const CONST`, `mod attributes`, `struct Struct`, plus 153 more. 1 explicit unsafe block(s) mark operations whose checking is part of the scenario. The expected end state is successful compilation without necessarily running the binary.

## Dependencies

Edition directives: `edition:2024`. Configuration directives: `revisions: expanded hir`. Source-level dependencies include `std::prelude::rust_2024::*`, `self::prelude::*`, `extern crate core`, `extern crate self`, `crate::{expressions, items::item_use}`, `core::*`. Nightly feature gates appear in crate attributes: `auto_traits`, `box_patterns`, `builtin_syntax`, `const_trait_impl`, `coroutines`.

## Integration Points

The file integrates with the Rust compiler UI test suite at `tests/ui/unpretty/exhaustive.rs`. Compiletest reads the directives (`revisions: expanded hir`, `[expanded]compile-flags: -Zunpretty=expanded`, `[expanded]check-pass`, `[hir]compile-flags: -Zunpretty=hir`, `[hir]check-fail`, `edition:2024`), compiles the crate with the requested mode, and compares success, runtime behavior, or diagnostics against checked expectations. It is relevant to compiler components responsible for rustc unpretty/HIR/MIR/AST pretty-printing output stability.

## Risks

Unsafe operations and union field access must remain test-only patterns; changing them casually can introduce UB in run-pass tests or weaken the intended compiler diagnostic. Macro expansion can hide the original source span, so fixes must preserve diagnostics at the user-facing invocation site. Auxiliary crate dependencies require synchronized updates between the fixture and the consuming UI test.

## Test/Build Signals

Compiletest directives: `revisions: expanded hir`, `[expanded]compile-flags: -Zunpretty=expanded`, `[expanded]check-pass`, `[hir]compile-flags: -Zunpretty=hir`, `[hir]check-fail`, `edition:2024`. Inline diagnostic markers: none. For local validation, run the Rust UI test harness on `sources/rust/tests/ui/unpretty/exhaustive.rs` or compile the file with the directive-equivalent flags; success or stderr-baseline comparison is the main signal. The report was generated from this source file only and does not imply that the test was executed here.
