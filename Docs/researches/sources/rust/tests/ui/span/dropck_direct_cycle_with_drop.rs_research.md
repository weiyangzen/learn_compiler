# Research: sources/rust/tests/ui/span/dropck_direct_cycle_with_drop.rs

## Purpose
`dropck_direct_cycle_with_drop.rs` is a Rust compiler UI test for diagnostic span regression validation. Rust UI coverage for diagnostic span quality across borrow checking, drop checking, trait impl errors, feature gates, imports, and error codes. Its visible test surface includes struct `D`, impl `D<'a>`, fn `new`, impl `Drop for D<'a>`, fn `drop`, fn `g`. It is driven by default compiletest behavior, and its inline markers indicate a compile-fail or diagnostic-shape signal with 2 diagnostic expectation(s).

## Important APIs and Data Structures
- line 18: `struct` `D` declared as `struct D<'a> {`
- line 23: `impl` `D<'a>` declared as `impl<'a> D<'a> {`
- line 24: `fn` `new` declared as `fn new(name: String) -> D<'a> { D { name: name, p: Cell::new(None) } }`
- line 27: `impl` `Drop for D<'a>` declared as `impl<'a> Drop for D<'a> {`
- line 28: `fn` `drop` declared as `fn drop(&mut self) {`
- line 34: `fn` `g` declared as `fn g() {`
- line 42: `fn` `main` declared as `fn main() {`

Directive and attribute surface:
- No compiletest directives or Rust attributes were detected in this source file.

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- line 4: `// sibling, but also implements a drop method that prints out its own`
- line 7: `// By setting up a cyclic structure, the drop code cannot possibly`
- line 28: `fn drop(&mut self) {`
- line 30: `self.name, self.p.get().map(|d| &d.name));`
- line 36: `d1.p.set(Some(&d2));`
- line 38: `d2.p.set(Some(&d1));`

## Dependencies
- line 16: `use std::cell::Cell`
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/span` and contributes to the `span` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/span/dropck_direct_cycle_with_drop.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `lifetime`, `drop`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.
- Span-focused tests are sensitive to parser, HIR lowering, MIR borrow-check, and suggestion-label movement.

## Test and Build Signals
- Source size: 44 line(s); detected named item count: 7.
- Inline diagnostic expectations: 2 marker(s).
- Compiletest directives: none visible; default UI behavior applies.
- Representative diagnostics: line 37: `//~^ ERROR `d2` does not live long enough` | line 39: `//~^ ERROR `d1` does not live long enough`
- Source comments that document intent: line 1: `// A simple example of an unsound mixing of cyclic structure and Drop.` | line 3: `// Each `D` has a name and an optional reference to another `D`` | line 4: `// sibling, but also implements a drop method that prints out its own` | line 5: `// name as well as the name of its sibling.`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
