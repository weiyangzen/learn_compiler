# Research: sources/rust/tests/ui/self/elision/alias-async.rs

## Purpose
`alias-async.rs` is a Rust compiler UI test for receiver lifetime elision validation. Rust UI coverage for explicit `self`, `Self`, receiver typing, arbitrary self types, object dispatch, and lifetime elision around method receivers. Its visible test surface includes struct `Struct`, type `Alias`, impl `Struct`, fn `alias`, fn `box_Alias`, fn `rc_Alias`. It is driven by //@ check-pass, //@ edition:2018, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 8: `struct` `Struct` declared as `struct Struct { }`
- line 10: `type` `Alias` declared as `type Alias = Struct;`
- line 12: `impl` `Struct` declared as `impl Struct {`
- line 15: `fn` `alias` declared as `async fn alias(self: Alias, f: &u32) -> &u32 {`
- line 19: `fn` `box_Alias` declared as `async fn box_Alias(self: Box<Alias>, f: &u32) -> &u32 {`
- line 23: `fn` `rc_Alias` declared as `async fn rc_Alias(self: Rc<Alias>, f: &u32) -> &u32 {`
- line 27: `fn` `box_box_Alias` declared as `async fn box_box_Alias(self: Box<Box<Alias>>, f: &u32) -> &u32 {`
- line 31: `fn` `box_rc_Alias` declared as `async fn box_rc_Alias(self: Box<Rc<Alias>>, f: &u32) -> &u32 {`
- line 36: `fn` `main` declared as `fn main() { }`

Directive and attribute surface:
- line 1: `//@ check-pass`
- line 2: `//@ edition:2018`
- line 4: `#![allow(non_snake_case)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- line 6: `use std::rc::Rc`
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/self/elision` and contributes to the `self` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/self/elision/alias-async.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.

## Risks
- Risk-sensitive constructs visible in the source: `async`.

## Test and Build Signals
- Source size: 36 line(s); detected named item count: 9.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@ check-pass; //@ edition:2018
- Attributes/features: #![allow(non_snake_case)]
- Source comments that document intent: line 13: `// Test using an alias for `Struct`:`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
