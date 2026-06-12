# Research: sources/rust/tests/rustdoc-html/staged-api-deprecated-unstable-32374.rs

## Purpose

`sources/rust/tests/rustdoc-html/staged-api-deprecated-unstable-32374.rs` is a Rust rustdoc HTML test fixture for rustdoc HTML rendering, centered on the `staged-api-deprecated-unstable-32374` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics. Doc comments in the fixture are part of the observable rustdoc output.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- struct T
- struct U

Important crate/item attributes include:
- #![feature(staged_api)]
- #![doc(issue_tracker_base_url = "https://issue_url/")]
- #![unstable(feature = "test", issue = "32374")]
- #![crate_name="issue_32374"]
- #[deprecated(since = "1.0.0", note = "text")]
- #[unstable(feature = "test", issue = "32374")]
- #[deprecated(since = "1.0.0", note = "deprecated")]
- #[unstable(feature = "test", issue = "32374", reason = "unstable")]

Representative documentation payload:
- Docs

Compiletest directives are part of the test API:
- //@ matches issue_32374/index.html '//dt/span[@class="stab deprecated"]' 'Deprecated'
- //@ matches issue_32374/index.html '//dt/span[@class="stab unstable"]' 'Experimental'
- //@ matches issue_32374/index.html '//dd/text()' 'Docs'
- //@ has issue_32374/struct.T.html '//*[@class="stab deprecated"]/span' '👎'
- //@ has issue_32374/struct.T.html '//*[@class="stab deprecated"]/span' \
- //@ hasraw - '<code>test</code>&nbsp;<a href="https://issue_url/32374">#32374</a>'
- //@ matches issue_32374/struct.T.html '//*[@class="stab unstable"]' '🔬'
- //@ matches issue_32374/struct.T.html '//*[@class="stab unstable"]' \

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for rustdoc HTML rendering, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- No explicit imports or auxiliary crate dependencies were found; the fixture depends on rustdoc, compiletest, and the standard/prelude environment.

## Integration Points

`sources/rust/tests/rustdoc-html/staged-api-deprecated-unstable-32374.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/staged-api-deprecated-unstable-32374.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is rustdoc HTML rendering; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a rustdoc HTML rendering fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Doc comment wording, markdown normalization, or heading generation may be part of the expected output.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ matches issue_32374/index.html '//dt/span[@class="stab deprecated"]' 'Deprecated'
- //@ matches issue_32374/index.html '//dt/span[@class="stab unstable"]' 'Experimental'
- //@ matches issue_32374/index.html '//dd/text()' 'Docs'
- //@ has issue_32374/struct.T.html '//*[@class="stab deprecated"]/span' '👎'
- //@ has issue_32374/struct.T.html '//*[@class="stab deprecated"]/span' \
- //@ hasraw - '<code>test</code>&nbsp;<a href="https://issue_url/32374">#32374</a>'
- //@ matches issue_32374/struct.T.html '//*[@class="stab unstable"]' '🔬'
- //@ matches issue_32374/struct.T.html '//*[@class="stab unstable"]' \
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
