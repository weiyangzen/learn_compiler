# Research: sources/rust/tests/rustdoc-html/private/missing-private-inlining-109258.rs

## Purpose

`sources/rust/tests/rustdoc-html/private/missing-private-inlining-109258.rs` is a Rust rustdoc HTML test fixture for private item visibility, centered on the `missing-private-inlining-109258` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- mod issue_109258
- mod priv_mod
- struct Foo

Important crate/item attributes include:
- #![crate_name = "foo"]

Compiletest directives are part of the test API:
- //@ has 'foo/index.html'
- //@ count - '//*[@id="main-content"]/h2[@class="section-header"]' 2
- //@ has - '//*[@id="main-content"]/h2[@class="section-header"]' 'Re-exports'
- //@ has - '//*[@id="main-content"]/h2[@class="section-header"]' 'Modules'
- //@ has - '//*[@id="reexport.Foo"]' 'pub use crate::issue_109258::Foo;'
- //@ has - '//*[@id="reexport.Foo"]//a[@href="issue_109258/struct.Foo.html"]' 'Foo'
- //@ !has 'foo/struct.Foo.html'
- //@ has 'foo/issue_109258/index.html'

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for private item visibility, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- pub use crate::issue_109258::Foo
- pub use self::priv_mod::Foo

## Integration Points

`sources/rust/tests/rustdoc-html/private/missing-private-inlining-109258.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/private/missing-private-inlining-109258.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is private item visibility; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a private item visibility fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Visibility changes can leak private items into public docs or suppress items that are intentionally documented under private-item modes.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ has 'foo/index.html'
- //@ count - '//*[@id="main-content"]/h2[@class="section-header"]' 2
- //@ has - '//*[@id="main-content"]/h2[@class="section-header"]' 'Re-exports'
- //@ has - '//*[@id="main-content"]/h2[@class="section-header"]' 'Modules'
- //@ has - '//*[@id="reexport.Foo"]' 'pub use crate::issue_109258::Foo;'
- //@ has - '//*[@id="reexport.Foo"]//a[@href="issue_109258/struct.Foo.html"]' 'Foo'
- //@ !has 'foo/struct.Foo.html'
- //@ has 'foo/issue_109258/index.html'
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
