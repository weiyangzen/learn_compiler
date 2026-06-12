# Research: sources/rust/tests/rustdoc-html/redirect-rename.rs

## Purpose

`sources/rust/tests/rustdoc-html/redirect-rename.rs` is a Rust rustdoc HTML test fixture for rustdoc HTML rendering, centered on the `redirect-rename` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- mod hidden
- struct Foo
- union U
- enum Empty
- const C
- static S
- mod bar
- struct Thing

Important crate/item attributes include:
- #![crate_name = "foo"]

Compiletest directives are part of the test API:
- //@ has foo/hidden/struct.Foo.html
- //@ has - '//p/a' '../../foo/struct.FooBar.html'
- //@ has foo/hidden/bar/index.html
- //@ has - '//p/a' '../../foo/baz/index.html'
- //@ has foo/hidden/bar/struct.Thing.html
- //@ has - '//p/a' '../../foo/baz/struct.Thing.html'
- //@ has foo/struct.FooBar.html
- //@ has foo/union.FooU.html

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for rustdoc HTML rendering, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- pub use hidden::Foo as FooBar
- pub use hidden::U as FooU
- pub use hidden::Empty as FooEmpty
- pub use hidden::C as FooC
- pub use hidden::S as FooS
- pub use hidden::bar as baz

## Integration Points

`sources/rust/tests/rustdoc-html/redirect-rename.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/redirect-rename.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is rustdoc HTML rendering; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a rustdoc HTML rendering fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ has foo/hidden/struct.Foo.html
- //@ has - '//p/a' '../../foo/struct.FooBar.html'
- //@ has foo/hidden/bar/index.html
- //@ has - '//p/a' '../../foo/baz/index.html'
- //@ has foo/hidden/bar/struct.Thing.html
- //@ has - '//p/a' '../../foo/baz/struct.Thing.html'
- //@ has foo/struct.FooBar.html
- //@ has foo/union.FooU.html
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
