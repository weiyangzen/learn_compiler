# Research: sources/rust/tests/rustdoc-html/macro-expansion/assoc-items-decl-macro.rs

## Purpose

`sources/rust/tests/rustdoc-html/macro-expansion/assoc-items-decl-macro.rs` is a Rust rustdoc HTML test fixture for macro expansion rendering, centered on the `assoc-items-decl-macro` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- macro first
- type P1
- fn u1
- trait C1
- type P1
- fn u1
- impl C1 for u32

Important crate/item attributes include:
- #![crate_name = "foo"]
- #![feature(decl_macro)]

Compiletest directives are part of the test API:
- //@ compile-flags: -Zunstable-options --generate-macro-expansion
- //@ has 'src/foo/assoc-items-decl-macro.rs.html'
- //@ matches - '//*[@class="expansion"]/*[@class="expanded"]' 'type P1 = bool;\nfn u1\(\) {}'

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for macro expansion rendering, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- No explicit imports or auxiliary crate dependencies were found; the fixture depends on rustdoc, compiletest, and the standard/prelude environment.

## Integration Points

`sources/rust/tests/rustdoc-html/macro-expansion/assoc-items-decl-macro.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/macro-expansion/assoc-items-decl-macro.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is macro expansion rendering; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a macro expansion rendering fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Macro expansion order and hygiene are central risks; changing exported names or generated items can invalidate both documentation and source-link assertions.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ compile-flags: -Zunstable-options --generate-macro-expansion
- //@ has 'src/foo/assoc-items-decl-macro.rs.html'
- //@ matches - '//*[@class="expansion"]/*[@class="expanded"]' 'type P1 = bool;\nfn u1\(\) {}'
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
