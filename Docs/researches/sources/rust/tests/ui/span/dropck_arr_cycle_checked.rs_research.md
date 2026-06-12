# Research: sources/rust/tests/ui/span/dropck_arr_cycle_checked.rs

## Purpose
`dropck_arr_cycle_checked.rs` is a Rust compiler UI test for diagnostic span regression validation. Rust UI coverage for diagnostic span quality across borrow checking, drop checking, trait impl errors, feature gates, imports, and error codes. Its visible test surface includes mod `s`, static `S_COUNT`, fn `next_count`, mod `id`, struct `Id`, impl `Id`. It is driven by default compiletest behavior, and its inline markers indicate a compile-fail or diagnostic-shape signal with 3 diagnostic expectation(s).

## Important APIs and Data Structures
- line 11: `mod` `s` declared as `mod s {`
- line 14: `static` `S_COUNT` declared as `static S_COUNT: AtomicUsize = AtomicUsize::new(0);`
- line 16: `fn` `next_count` declared as `pub fn next_count() -> usize {`
- line 21: `mod` `id` declared as `mod id {`
- line 24: `struct` `Id` declared as `pub struct Id {`
- line 29: `impl` `Id` declared as `impl Id {`
- line 30: `fn` `new` declared as `pub fn new() -> Id {`
- line 35: `fn` `count` declared as `pub fn count(&self) -> usize {`
- line 41: `impl` `Drop for Id` declared as `impl Drop for Id {`
- line 42: `fn` `drop` declared as `fn drop(&mut self) {`
- line 49: `trait` `HasId` declared as `trait HasId {`
- line 50: `fn` `count` declared as `fn count(&self) -> usize;`
- line 54: `struct` `CheckId` declared as `struct CheckId<T:HasId> {`
- line 59: `fn` `CheckId` declared as `fn CheckId<T:HasId>(t: T) -> CheckId<T> { CheckId{ v: t } }`
- line 61: `impl` `Drop for CheckId<T>` declared as `impl<T:HasId> Drop for CheckId<T> {`
- line 62: `fn` `drop` declared as `fn drop(&mut self) {`
- line 68: `struct` `B` declared as `struct B<'a> {`
- line 73: `impl` `HasId for Cell<Option<&'a B<'a>>>` declared as `impl<'a> HasId for Cell<Option<&'a B<'a>>> {`
- ... 5 additional entries omitted from this compact per-file report

Directive and attribute surface:
- line 23: `#[derive(Debug)]`
- line 53: `#[derive(Debug)]`
- line 58: `#[allow(non_snake_case)]`
- line 67: `#[derive(Debug)]`

## Control Flow
Compiletest first applies the file directives and requested revisions/flags, then rustc parses, resolves, lowers, and type-checks the crate. Runtime control, when enabled by run-pass-style directives, enters `main`; otherwise `main` still provides the primary body for receiver calls, casts, assertions, or diagnostic triggers.

Compiler-sensitive statements and calls:
- line 17: `S_COUNT.fetch_add(1, Ordering::SeqCst) + 1`
- line 42: `fn drop(&mut self) {`
- line 62: `fn drop(&mut self) {`
- line 63: `assert!(self.v.count() > 0);`
- line 75: `match self.get() {`
- line 77: `Some(b) => b.id.count(),`
- line 93: `b1.a[0].v.set(Some(&b2));`
- line 95: `b1.a[1].v.set(Some(&b3));`
- line 97: `b2.a[0].v.set(Some(&b2));`
- line 98: `b2.a[1].v.set(Some(&b3));`
- line 99: `b3.a[0].v.set(Some(&b1));`
- line 101: `b3.a[1].v.set(Some(&b2));`

## Dependencies
- line 8: `use std::cell::Cell`
- line 9: `use id::Id`
- line 12: `use std::sync::atomic::{AtomicUsize, Ordering}`
- line 22: `use crate::s`
- Direct `std` or `core` paths tie the test to library signatures and lang-item behavior.

## Integration Points
- The file lives in `sources/rust/tests/ui/span` and contributes to the `span` portion of the Rust UI suite.
- The expected output artifact is the compiletest result for this exact source path, with this research report mirrored at `Docs/researches/sources/rust/tests/ui/span/dropck_arr_cycle_checked.rs_research.md`.
- Inline `//~` annotations connect specific source spans to expected stderr labels and diagnostic wording.

## Risks
- Risk-sensitive constructs visible in the source: `drop`.
- Diagnostic text, span, or suggestion refactors can fail the test without a semantic regression.
- Span-focused tests are sensitive to parser, HIR lowering, MIR borrow-check, and suggestion-label movement.

## Test and Build Signals
- Source size: 106 line(s); detected named item count: 23.
- Inline diagnostic expectations: 3 marker(s).
- Compiletest directives: none visible; default UI behavior applies.
- Attributes/features: #[derive(Debug)]; #[derive(Debug)]; #[allow(non_snake_case)]; #[derive(Debug)]
- Representative diagnostics: line 94: `//~^ ERROR `b2` does not live long enough` | line 96: `//~^ ERROR `b3` does not live long enough` | line 100: `//~^ ERROR `b1` does not live long enough`
- Source comments that document intent: line 1: `// Reject mixing cyclic structure and Drop when using fixed length` | line 2: `// arrays.` | line 4: `// (Compare against ui/span/dropck_vec_cycle_checked.rs)` | line 94: `//~^ ERROR `b2` does not live long enough`

## Source-Only Notes
This report was derived only from the listed source file and its in-file directives, declarations, imports, comments, and diagnostic markers. It does not edit or depend on any checklist state.
