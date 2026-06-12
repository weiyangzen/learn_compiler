# Research: sources/rust/tests/ui/self/elision/ref-alias-async.rs

## Purpose
`ref-alias-async.rs` is a Rust compiler UI test for receiver lifetime elision validation. Rust UI coverage for explicit `self`, `Self`, receiver typing, arbitrary self types, object dispatch, and lifetime elision around method receivers. Its visible test surface includes struct `Struct`, type `Alias`, impl `Struct`, fn `ref_Alias`, fn `box_ref_Alias`, fn `pin_ref_Alias`. It is driven by //@ edition:2018, //@ check-pass, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 8: `struct` `Struct` declared as `struct Struct { }`
- line 10: `type` `Alias` declared as `type Alias = Struct;`
- line 12: `impl` `Struct` declared as `impl Struct {`
- line 18: `fn` `ref_Alias` declared as `async fn ref_Alias(self: &Alias, f: &u32) -> &u32 {`
- line 22: `fn` `box_ref_Alias` declared as `async fn box_ref_Alias(self: Box<&Alias>, f: &u32) -> &u32 {`
- line 26: `fn` `pin_ref_Alias` declared as `async fn pin_ref_Alias(self: Pin<&Alias>, f: &u32) -> &u32 {`
- line 30: `fn` `box_box_ref_Alias` declared as `async fn box_box_ref_Alias(self: Box<Box<&Alias>>, f: &u32) -> &u32 {`
- line 34: `fn` `box_pin_ref_Alias` declared as `async fn box_pin_ref_Alias(self: Box<Pin<&Alias>>, f: &u32) -> &u32 {`
- line 39: `fn` `main` declared as `fn main() { }`

Directive and attribute surface:
- line 1: `//@ edition:2018`
- line 2: `//@ check-pass`
- line 4: `#![allow(non_snake_case)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- line 6: `use std::pin::Pin`
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/self/elision` and contributes to the `self` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/self/elision/ref-alias-async.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.

## Risks
- Risk-sensitive constructs visible in the source: `async`.

## Test and Build Signals
- Source size: 39 line(s); detected named item count: 9.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@ edition:2018; //@ check-pass
- Attributes/features: #![allow(non_snake_case)]
- Source comments that document intent: line 13: `// Test using an alias for `Struct`:` | line 15: `// FIXME. We currently fail to recognize this as the self type, which` | line 16: `// feels like a bug.`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
