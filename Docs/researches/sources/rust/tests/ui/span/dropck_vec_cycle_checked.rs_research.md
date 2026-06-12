# Research: sources/rust/tests/ui/span/dropck_vec_cycle_checked.rs

## Purpose
`dropck_vec_cycle_checked.rs` is a Rust compiler UI test for diagnostic span regression validation. Rust UI coverage for diagnostic span quality across borrow checking, drop checking, trait impl errors, feature gates, imports, and error codes. Its visible test surface includes mod `s`, static `S_COUNT`, fn `next_count`, mod `id`, struct `Id`, impl `Id`. It is driven by default compiletest behavior, and its inline markers indicate a compile-fail or diagnostic-shape signal with 3 diagnostic expectation(s).

## Important APIs and Data Structures
- line 8: `mod` `s` declared as `mod s {`
- line 11: `static` `S_COUNT` declared as `static S_COUNT: AtomicUsize = AtomicUsize::new(0);`
- line 13: `fn` `next_count` declared as `pub fn next_count() -> usize {`
- line 18: `mod` `id` declared as `mod id {`
- line 21: `struct` `Id` declared as `pub struct Id {`
- line 26: `impl` `Id` declared as `impl Id {`
- line 27: `fn` `new` declared as `pub fn new() -> Id {`
- line 32: `fn` `count` declared as `pub fn count(&self) -> usize {`
- line 38: `impl` `Drop for Id` declared as `impl Drop for Id {`
- line 39: `fn` `drop` declared as `fn drop(&mut self) {`
- line 46: `trait` `HasId` declared as `trait HasId {`
- line 47: `fn` `count` declared as `fn count(&self) -> usize;`
- line 51: `struct` `CheckId` declared as `struct CheckId<T:HasId> {`
- line 56: `fn` `CheckId` declared as `fn CheckId<T:HasId>(t: T) -> CheckId<T> { CheckId{ v: t } }`
- line 58: `impl` `Drop for CheckId<T>` declared as `impl<T:HasId> Drop for CheckId<T> {`
- line 59: `fn` `drop` declared as `fn drop(&mut self) {`
- line 65: `struct` `C` declared as `struct C<'a> {`
- line 70: `impl` `HasId for Cell<Option<&'a C<'a>>>` declared as `impl<'a> HasId for Cell<Option<&'a C<'a>>> {`
- ... 5 additional entries omitted from this compact per-file report

Directive and attribute surface:
- line 20: `#[derive(Debug)]`
- line 50: `#[derive(Debug)]`
- line 55: `#[allow(non_snake_case)]`
- line 64: `#[derive(Debug)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- line 14: `S_COUNT.fetch_add(1, Ordering::SeqCst) + 1`
- line 39: `fn drop(&mut self) {`
- line 59: `fn drop(&mut self) {`
- line 60: `assert!(self.v.count() > 0);`
- line 72: `match self.get() {`
- line 74: `Some(c) => c.id.count(),`
- line 91: `c1.v.push(CheckId(Cell::new(None)));`
- line 92: `c1.v.push(CheckId(Cell::new(None)));`
- line 93: `c2.v.push(CheckId(Cell::new(None)));`
- line 94: `c2.v.push(CheckId(Cell::new(None)));`
- line 95: `c3.v.push(CheckId(Cell::new(None)));`
- line 96: `c3.v.push(CheckId(Cell::new(None)));`
- line 98: `c1.v[0].v.set(Some(&c2));`
- line 100: `c1.v[1].v.set(Some(&c3));`
- ... 4 additional entries omitted from this compact per-file report

## Dependencies
- line 5: `use std::cell::Cell`
- line 6: `use id::Id`
- line 9: `use std::sync::atomic::{AtomicUsize, Ordering}`
- line 19: `use crate::s`
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/span` and contributes to the `span` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/span/dropck_vec_cycle_checked.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `drop`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.
- Span-focused tests are sensitive to parser, HIR lowering, MIR borrow-check, and suggestion-label movement.

## Test and Build Signals
- Source size: 111 line(s); detected named item count: 23.
- Inline diagnostic expectations: 3 marker(s).
- Compiletest directives: none visible; default UI behavior applies.
- Attributes/features: #[derive(Debug)]; #[derive(Debug)]; #[allow(non_snake_case)]; #[derive(Debug)]
- Representative diagnostics: line 99: `//~^ ERROR `c2` does not live long enough` | line 101: `//~^ ERROR `c3` does not live long enough` | line 105: `//~^ ERROR `c1` does not live long enough`
- Source comments that document intent: line 1: `// Reject mixing cyclic structure and Drop when using Vec.` | line 3: `// (Compare against ui/span/dropck_arr_cycle_checked.rs)` | line 99: `//~^ ERROR `c2` does not live long enough` | line 101: `//~^ ERROR `c3` does not live long enough`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
