# Research: sources/rust/tests/rustdoc-html/stability.rs

## Purpose

`sources/rust/tests/rustdoc-html/stability.rs` is a Rust rustdoc HTML test fixture for rustdoc HTML rendering, centered on the `stability` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics. Doc comments in the fixture are part of the observable rustdoc output.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- struct AaStable
- struct Unstable
- struct ZzStable
- mod unstable
- struct StableInUnstable
- mod stable_in_unstable
- struct Inner
- impl super

Important crate/item attributes include:
- #![feature(staged_api)]
- #![feature(rustc_attrs)]
- #![feature(rustdoc_internals)]
- #![stable(feature = "core", since = "1.6.0")]
- #[stable(feature = "rust2", since = "2.2.2")]
- #[unstable(feature = "test", issue = "none")]
- #[stable(feature = "rust2", since = "2.2.2")]
- #[unstable(feature = "unstable", issue = "none")]

Representative documentation payload:
- #[doc(hidden)]
- #[doc(inline)]
- #[doc(inline)]
- #[doc(inline)]
- #[doc(inline)]
- These will inherit the crate stability.
- #[doc(inline)]
- #[doc(inline)]

Compiletest directives are part of the test API:
- //@ has stability/index.html
- //@ has - '//dl[@class="item-table"]/dt[1]//a' AaStable
- //@ has - '//dl[@class="item-table"]/dt[2]//a' ZzStable
- //@ has - '//dl[@class="item-table"]/dt[3]//a' Unstable
- //@ has stability/struct.Unstable.html \
- //@ count stability/struct.Unstable.html '//span[@class="stab unstable"]' 0
- //@ !hasraw stability/unstable/struct.StableInUnstable.html \
- //@ has - '//div[@class="stab unstable"]' 'experimental'

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for rustdoc HTML rendering, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- pub use crate::unstable::StableInUnstable
- pub use crate::unstable::stable_in_unstable
- pub use crate::stable_later::StableInLater
- pub use crate::stable_later::stable_in_later
- pub use crate::unstable::StableInUnstable
- pub use crate::unstable::stable_in_unstable
- pub use crate::stable_later::StableInLater
- pub use crate::stable_later::stable_in_later

## Integration Points

`sources/rust/tests/rustdoc-html/stability.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/stability.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is rustdoc HTML rendering; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a rustdoc HTML rendering fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Doc comment wording, markdown normalization, or heading generation may be part of the expected output.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ has stability/index.html
- //@ has - '//dl[@class="item-table"]/dt[1]//a' AaStable
- //@ has - '//dl[@class="item-table"]/dt[2]//a' ZzStable
- //@ has - '//dl[@class="item-table"]/dt[3]//a' Unstable
- //@ has stability/struct.Unstable.html \
- //@ count stability/struct.Unstable.html '//span[@class="stab unstable"]' 0
- //@ !hasraw stability/unstable/struct.StableInUnstable.html \
- //@ has - '//div[@class="stab unstable"]' 'experimental'
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
