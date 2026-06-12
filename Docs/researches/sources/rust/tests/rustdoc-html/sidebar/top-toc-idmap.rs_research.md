# Research: sources/rust/tests/rustdoc-html/sidebar/top-toc-idmap.rs

## Purpose

`sources/rust/tests/rustdoc-html/sidebar/top-toc-idmap.rs` is a Rust rustdoc HTML test fixture for sidebar and table-of-contents rendering, centered on the `top-toc-idmap` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics. Doc comments in the fixture are part of the observable rustdoc output.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- struct MyStruct

Important crate/item attributes include:
- #![crate_name = "foo"]
- #![feature(lazy_type_alias)]
- #![allow(incomplete_features)]

Representative documentation payload:
- # Structs
- This header has the same name as a built-in header,
- and we need to make sure they're disambiguated with
- suffixes.
- Module-like headers get derived from the internal ID map,
- so the *internal* one gets a suffix here. To make sure it
- works right, the one in the `top-toc` needs to match the one
- in the `top-doc`, and the one that's not in the `top-doc`

Compiletest directives are part of the test API:
- //@ has foo/index.html
- //@ has - '//section[@id="rustdoc-toc"]/ul[@class="block top-toc"]/li/a[@href="#structs"]' 'Structs'
- //@ has - '//details[@class="toggle top-doc"]/div[@class="docblock"]/h2[@id="structs"]' 'Structs'
- //@ has - '//section[@id="rustdoc-toc"]/ul[@class="block"]/li/a[@href="#structs-1"]' 'Structs'
- //@ has - '//section[@id="main-content"]/h2[@id="structs-1"]' 'Structs'
- //@ has foo/struct.MyStruct.html
- //@ has - '//section[@id="rustdoc-toc"]/ul[@class="block top-toc"]/li/a[@href="#fields-1"]' 'Fields'
- //@ has - '//details[@class="toggle top-doc"]/div[@class="docblock"]/h2[@id="fields-1"]' 'Fields'

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for sidebar and table-of-contents rendering, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- No explicit imports or auxiliary crate dependencies were found; the fixture depends on rustdoc, compiletest, and the standard/prelude environment.

## Integration Points

`sources/rust/tests/rustdoc-html/sidebar/top-toc-idmap.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/sidebar/top-toc-idmap.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is sidebar and table-of-contents rendering; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a sidebar and table-of-contents rendering fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Doc comment wording, markdown normalization, or heading generation may be part of the expected output.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ has foo/index.html
- //@ has - '//section[@id="rustdoc-toc"]/ul[@class="block top-toc"]/li/a[@href="#structs"]' 'Structs'
- //@ has - '//details[@class="toggle top-doc"]/div[@class="docblock"]/h2[@id="structs"]' 'Structs'
- //@ has - '//section[@id="rustdoc-toc"]/ul[@class="block"]/li/a[@href="#structs-1"]' 'Structs'
- //@ has - '//section[@id="main-content"]/h2[@id="structs-1"]' 'Structs'
- //@ has foo/struct.MyStruct.html
- //@ has - '//section[@id="rustdoc-toc"]/ul[@class="block top-toc"]/li/a[@href="#fields-1"]' 'Fields'
- //@ has - '//details[@class="toggle top-doc"]/div[@class="docblock"]/h2[@id="fields-1"]' 'Fields'
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
