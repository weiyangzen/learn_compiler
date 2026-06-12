# Research: sources/rust/tests/rustdoc-html/private/files-creation-private.rs

## Purpose

`sources/rust/tests/rustdoc-html/private/files-creation-private.rs` is a Rust rustdoc HTML test fixture for private item visibility, centered on the `files-creation-private` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- mod private
- struct Foo
- mod foo
- mod subfoo

Important crate/item attributes include:
- #![crate_name="foo"]

Compiletest directives are part of the test API:
- //@ files "foo" \
- //@ files "foo/bar" '["index.html", "sidebar-items.js"]'
- //@ !has "foo/priv/index.html"
- //@ !has "foo/priv/struct.Foo.html"
- //@ has "foo/struct.Bar.html"
- //@ !has "foo/foo/index.html"
- //@ has "foo/bar/index.html"

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for private item visibility, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- pub use crate::private::Foo as Bar
- pub use crate::foo::subfoo as bar

## Integration Points

`sources/rust/tests/rustdoc-html/private/files-creation-private.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/private/files-creation-private.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is private item visibility; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a private item visibility fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Visibility changes can leak private items into public docs or suppress items that are intentionally documented under private-item modes.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ files "foo" \
- //@ files "foo/bar" '["index.html", "sidebar-items.js"]'
- //@ !has "foo/priv/index.html"
- //@ !has "foo/priv/struct.Foo.html"
- //@ has "foo/struct.Bar.html"
- //@ !has "foo/foo/index.html"
- //@ has "foo/bar/index.html"
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
