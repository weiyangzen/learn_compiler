# Research: sources/rust/tests/rustdoc-html/intra-doc/macros-disambiguators.rs

## Purpose

`sources/rust/tests/rustdoc-html/intra-doc/macros-disambiguators.rs` is a Rust rustdoc HTML test fixture for intra-doc link resolution, centered on the `macros-disambiguators` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics. Doc comments in the fixture are part of the observable rustdoc output.

## Important APIs/Data Structures

Important crate/item attributes include:
- #![crate_name = "foo"]
- #![deny(rustdoc::broken_intra_doc_links)]
- #[macro_export]

Representative documentation payload:
- [foo!()]
- [foo!{}]
- [foo![]](foo![])
- [foo1](foo!())
- [foo2](foo!{})
- [foo3](foo![])

Compiletest directives are part of the test API:
- //@ has foo/index.html '//a[@href="macro.foo.html"]' 'foo!()'
- //@ has - '//a[@href="macro.foo.html"]' 'foo!{}'
- //@ has - '//a[@href="macro.foo.html"]' 'foo![]'
- //@ has - '//a[@href="macro.foo.html"]' 'foo1'
- //@ has - '//a[@href="macro.foo.html"]' 'foo2'
- //@ has - '//a[@href="macro.foo.html"]' 'foo3'

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. The fixture relies mostly on attributes, comments, or compile flags rather than a large item graph. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for intra-doc link resolution, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- No explicit imports or auxiliary crate dependencies were found; the fixture depends on rustdoc, compiletest, and the standard/prelude environment.

## Integration Points

`sources/rust/tests/rustdoc-html/intra-doc/macros-disambiguators.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/intra-doc/macros-disambiguators.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is intra-doc link resolution; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a intra-doc link resolution fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Macro expansion order and hygiene are central risks; changing exported names or generated items can invalidate both documentation and source-link assertions. Intra-doc links are sensitive to namespace disambiguation, primitive lookup, self paths, reexports, and private items. Doc comment wording, markdown normalization, or heading generation may be part of the expected output.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ has foo/index.html '//a[@href="macro.foo.html"]' 'foo!()'
- //@ has - '//a[@href="macro.foo.html"]' 'foo!{}'
- //@ has - '//a[@href="macro.foo.html"]' 'foo![]'
- //@ has - '//a[@href="macro.foo.html"]' 'foo1'
- //@ has - '//a[@href="macro.foo.html"]' 'foo2'
- //@ has - '//a[@href="macro.foo.html"]' 'foo3'
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
