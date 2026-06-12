# Research: sources/rust/tests/ui/self/elision/ref-alias.rs

## Purpose
`ref-alias.rs` is a Rust compiler UI test for receiver lifetime elision validation. Rust UI coverage for explicit `self`, `Self`, receiver typing, arbitrary self types, object dispatch, and lifetime elision around method receivers. Its visible test surface includes struct `Struct`, type `Alias`, impl `Struct`, fn `ref_Alias`, fn `box_ref_Alias`, fn `pin_ref_Alias`. It is driven by //@ check-pass, and its inline markers indicate a pass/build/run signal with 0 diagnostic expectation(s).

## Important APIs and Data Structures
- line 7: `struct` `Struct` declared as `struct Struct { }`
- line 9: `type` `Alias` declared as `type Alias = Struct;`
- line 11: `impl` `Struct` declared as `impl Struct {`
- line 17: `fn` `ref_Alias` declared as `fn ref_Alias(self: &Alias, f: &u32) -> &u32 {`
- line 21: `fn` `box_ref_Alias` declared as `fn box_ref_Alias(self: Box<&Alias>, f: &u32) -> &u32 {`
- line 25: `fn` `pin_ref_Alias` declared as `fn pin_ref_Alias(self: Pin<&Alias>, f: &u32) -> &u32 {`
- line 29: `fn` `box_box_ref_Alias` declared as `fn box_box_ref_Alias(self: Box<Box<&Alias>>, f: &u32) -> &u32 {`
- line 33: `fn` `box_pin_ref_Alias` declared as `fn box_pin_ref_Alias(self: Box<Pin<&Alias>>, f: &u32) -> &u32 {`
- line 38: `fn` `main` declared as `fn main() { }`

Directive and attribute surface:
- line 1: `//@ check-pass`
- line 3: `#![allow(non_snake_case)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- No assertion, intrinsic, method-call, or unsafe-operation pattern was detected by the source scan; item well-formedness is the main control signal.

## Dependencies
- line 5: `use std::pin::Pin`
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/self/elision` and contributes to the `self` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/self/elision/ref-alias.rs_research.md`.
- With no inline diagnostic markers, integration depends on successful compile/run behavior or external stderr expectations from the UI harness.

## Risks
- Risk-sensitive constructs visible in the source: no special high-risk keyword cluster beyond normal Rust UI-test syntax.

## Test and Build Signals
- Source size: 38 line(s); detected named item count: 9.
- Inline diagnostic expectations: 0 marker(s).
- Compiletest directives: //@ check-pass
- Attributes/features: #![allow(non_snake_case)]
- Source comments that document intent: line 12: `// Test using an alias for `Struct`:` | line 14: `// FIXME. We currently fail to recognize this as the self type, which` | line 15: `// feels like a bug.`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
