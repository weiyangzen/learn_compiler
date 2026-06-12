# Research: sources/rust/tests/rustdoc-html/smart-punct.rs

## Purpose

`sources/rust/tests/rustdoc-html/smart-punct.rs` is a Rust rustdoc HTML test fixture for rustdoc HTML rendering, centered on the `smart-punct` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics. Doc comments in the fixture are part of the observable rustdoc output.

## Important APIs/Data Structures

Important crate/item attributes include:
- #![crate_name = "foo"]

Representative documentation payload:
- This is the "start" of the 'document'! How'd you know that "it's" the start?
- # Header with "smart punct'"
- [link with "smart punct'" -- yessiree!][]
- [link with "smart punct'" -- yessiree!]: https://www.rust-lang.org
- # Code should not be smart-punct'd
- `this inline code -- it shouldn't have "smart punct"`
- ```
- let x = "don't smart-punct me -- please!";

Compiletest directives are part of the test API:
- //@ has "foo/index.html" "//p" "This is the “start” of the ‘document’! How’d you know that “it’s” the start?"
- //@ has "foo/index.html" "//h2" "Header with “smart punct’”"
- //@ has "foo/index.html" '//a[@href="https://www.rust-lang.org"]' "link with “smart punct’” – yessiree!"
- //@ has "foo/index.html" '//code' "this inline code -- it shouldn't have \"smart punct\""
- //@ has "foo/index.html" '//pre' "let x = \"don't smart-punct me -- please!\";"
- //@ has "foo/index.html" '//pre' "I say \"don't smart-punct me -- please!\""

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. The fixture relies mostly on attributes, comments, or compile flags rather than a large item graph. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for rustdoc HTML rendering, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- No explicit imports or auxiliary crate dependencies were found; the fixture depends on rustdoc, compiletest, and the standard/prelude environment.

## Integration Points

`sources/rust/tests/rustdoc-html/smart-punct.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/smart-punct.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is rustdoc HTML rendering; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a rustdoc HTML rendering fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Doc comment wording, markdown normalization, or heading generation may be part of the expected output.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ has "foo/index.html" "//p" "This is the “start” of the ‘document’! How’d you know that “it’s” the start?"
- //@ has "foo/index.html" "//h2" "Header with “smart punct’”"
- //@ has "foo/index.html" '//a[@href="https://www.rust-lang.org"]' "link with “smart punct’” – yessiree!"
- //@ has "foo/index.html" '//code' "this inline code -- it shouldn't have \"smart punct\""
- //@ has "foo/index.html" '//pre' "let x = \"don't smart-punct me -- please!\";"
- //@ has "foo/index.html" '//pre' "I say \"don't smart-punct me -- please!\""
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
