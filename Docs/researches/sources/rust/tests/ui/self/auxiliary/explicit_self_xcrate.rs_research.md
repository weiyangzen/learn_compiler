# Research: sources/rust/tests/ui/self/auxiliary/explicit_self_xcrate.rs

## Purpose
`explicit_self_xcrate.rs` is a Rust compiler UI test for explicit self and method receiver validation. Rust UI coverage for explicit `self`, `Self`, receiver typing, arbitrary self types, object dispatch, and lifetime elision around method receivers. Its visible test surface includes trait `Foo`, fn `f`, struct `Bar`, impl `Foo for Bar`, fn `f`. It is driven by default compiletest behavior, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 1: `trait` `Foo` declared as `pub trait Foo {`
- line 3: `fn` `f` declared as `fn f(&self);`
- line 6: `struct` `Bar` declared as `pub struct Bar {`
- line 10: `impl` `Foo for Bar` declared as `impl Foo for Bar {`
- line 12: `fn` `f` declared as `fn f(&self) {`

Directive and attribute surface:
- line 2: `#[inline(always)]`
- line 11: `#[inline(always)]`

## Control Flow
This auxiliary crate is declaration-centered. Compiletest builds it before a dependent UI test, so the important flow is crate compilation, metadata emission, and later cross-crate lookup rather than standalone execution.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- No explicit `use` or `extern crate` dependency is declared; the file relies on local items, the Rust prelude, standard library defaults, compiler built-ins, or compiletest-provided context.
- Most dependencies are implicit rustc front-end rules, compiletest harness behavior, and the standard prelude.

## Integration Points
- The file lives in `sources/rust/tests/ui/self/auxiliary` and contributes to the `self` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/self/auxiliary/explicit_self_xcrate.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.
- As an auxiliary file, it is consumed by another listed or adjacent UI test rather than serving only as a standalone test entry.

## Risks
- Risk-sensitive constructs visible in the source: no special high-risk keyword cluster beyond normal Rust UI-test syntax.

## Test and Build Signals
- Source size: 15 line(s); detected named item count: 5.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: none visible; default UI behavior applies.
- Attributes/features: #[inline(always)]; #[inline(always)]

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
