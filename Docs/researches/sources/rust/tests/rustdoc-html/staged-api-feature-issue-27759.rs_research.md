# Research: sources/rust/tests/rustdoc-html/staged-api-feature-issue-27759.rs

## Purpose

`sources/rust/tests/rustdoc-html/staged-api-feature-issue-27759.rs` is a Rust rustdoc HTML test fixture for rustdoc HTML rendering, centered on the `staged-api-feature-issue-27759` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- mod unstable
- fn issue

Important crate/item attributes include:
- #![crate_name="issue_27759"]
- #![feature(staged_api)]
- #![doc(issue_tracker_base_url = "http://issue_url/")]
- #![unstable(feature="test", issue="27759")]
- #[unstable(feature="test", issue="27759")]
- #[unstable(feature="test_function", issue="12345")]

Compiletest directives are part of the test API:
- //@ has issue_27759/unstable/index.html
- //@ hasraw - '<code>test</code>&nbsp;<a href="http://issue_url/27759">#27759</a>'
- //@ has issue_27759/unstable/fn.issue.html
- //@ hasraw - '<code>test_function</code>&nbsp;<a href="http://issue_url/12345">#12345</a>'

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for rustdoc HTML rendering, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- No explicit imports or auxiliary crate dependencies were found; the fixture depends on rustdoc, compiletest, and the standard/prelude environment.

## Integration Points

`sources/rust/tests/rustdoc-html/staged-api-feature-issue-27759.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/staged-api-feature-issue-27759.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is rustdoc HTML rendering; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a rustdoc HTML rendering fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ has issue_27759/unstable/index.html
- //@ hasraw - '<code>test</code>&nbsp;<a href="http://issue_url/27759">#27759</a>'
- //@ has issue_27759/unstable/fn.issue.html
- //@ hasraw - '<code>test_function</code>&nbsp;<a href="http://issue_url/12345">#12345</a>'
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
