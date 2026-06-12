# Research: sources/rust/tests/rustdoc-ui/intra-doc/warning.rs

## Purpose
This source is a intra-doc link resolution test focused on warning. The file contains 14 documentation-comment lines, so rustdoc parsing of comments is central to the case. Expected annotations cover WARN diagnostics rather than normal successful documentation only.
Key local themes: `intra-doc`, `rustdoc`.

## Important APIs and Data Structures
Primary declared Rust items are `struct Foo`, `fn a`, `fn b`, `fn c`, `fn d`, `macro_rules! f`, `fn f`, `struct A`, `struct B`, `struct C`, `struct D`, `struct E`, plus 1 more items.
Attributes shape the test surface: `#[doc = "Foo\nbar [BarD`, `#[doc = $f`, `#[doc = "single line [error`, `#[doc = "single line with \"escaping\" [error`, `#[doc="Hello there!"`.
Documented links or markdown references include `[Foo::baz]`, `[Bar::foo]`, `[Uniooon::X]`, `[Qux::Z]`, `[Qux:Y]`, `[BarA]`, `[doc = "Foo\nbar [BarD]`, `[doc = $f]`, `[doc = "single line [error]`, `[doc = "single line with \"escaping\" [error]`.
Representative first code token: `pub struct Foo {`.

## Control Flow
The UI harness invokes rustdoc or rustc with the directives at the top of the file. The declared items (`struct Foo`, `fn a`, `fn b`, `fn c`, `fn d`, `macro_rules! f`, `fn f`, `struct A`) create the namespace, type, or diagnostic context under test. Annotated `//~` comments bind expected diagnostics to specific spans so stderr normalization can catch regressions.

## Dependencies
It depends on the rustdoc UI compiletest harness, including `.stderr`/`.stdout` comparison and rustdoc-specific flag handling.

## Integration Points
Integration points are rustdoc clean, markdown link collection, name resolution, and lint diagnostics.

## Risks
Diagnostic wording, span labels, or suggestion text can drift when rustdoc/rustc diagnostics change. Name-resolution tweaks may alter whether links resolve, warn once, or are filtered as private.

## Test and Build Signals
Compiletest/rustdoc directives include `check-pass`. Expected diagnostic markers: WARN=12. Crate/item attributes observed include `#[doc = "Foo\nbar [BarD`, `#[doc = $f`, `#[doc = "single line [error`, `#[doc = "single line with \"escaping\" [error`, `#[doc="Hello there!"`. The file has 84 lines, giving a compact UI-test surface for golden-output review.
