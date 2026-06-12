# Research: sources/rust/tests/rustdoc-html/macro-expansion/type-macro-expansion.rs

## Purpose

`sources/rust/tests/rustdoc-html/macro-expansion/type-macro-expansion.rs` is a Rust rustdoc HTML test fixture for macro expansion rendering, centered on the `type-macro-expansion` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- fn
- fn bar

Important crate/item attributes include:
- #![crate_name = "foo"]

Compiletest directives are part of the test API:
- //@ compile-flags: -Zunstable-options --generate-macro-expansion
- //@ has 'src/foo/type-macro-expansion.rs.html'
- //@ has - '//*[@class="expansion"]/*[@class="original"]/*[@class="macro"]' 'foo!'
- //@ has - '//*[@class="expansion"]/*[@class="original"]' 'foo!()'
- //@ has - '//*[@class="expansion"]/*[@class="expanded"]' 'fn(())'
- //@ has - '//*[@class="expansion"]/*[@class="original"]/*[@class="macro"]' 'foo!'
- //@ has - '//*[@class="expansion"]/*[@class="original"]' 'foo!(42)'
- //@ has - '//*[@class="expansion"]/*[@class="expanded"]' '[(); 1]'

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for macro expansion rendering, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- No explicit imports or auxiliary crate dependencies were found; the fixture depends on rustdoc, compiletest, and the standard/prelude environment.

## Integration Points

`sources/rust/tests/rustdoc-html/macro-expansion/type-macro-expansion.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/macro-expansion/type-macro-expansion.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is macro expansion rendering; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a macro expansion rendering fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Macro expansion order and hygiene are central risks; changing exported names or generated items can invalidate both documentation and source-link assertions.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ compile-flags: -Zunstable-options --generate-macro-expansion
- //@ has 'src/foo/type-macro-expansion.rs.html'
- //@ has - '//*[@class="expansion"]/*[@class="original"]/*[@class="macro"]' 'foo!'
- //@ has - '//*[@class="expansion"]/*[@class="original"]' 'foo!()'
- //@ has - '//*[@class="expansion"]/*[@class="expanded"]' 'fn(())'
- //@ has - '//*[@class="expansion"]/*[@class="original"]/*[@class="macro"]' 'foo!'
- //@ has - '//*[@class="expansion"]/*[@class="original"]' 'foo!(42)'
- //@ has - '//*[@class="expansion"]/*[@class="expanded"]' '[(); 1]'
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
