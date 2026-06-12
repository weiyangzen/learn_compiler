# Research: sources/rust/tests/rustdoc-html/reexport/private-mod-override-reexport.rs

## Purpose

`sources/rust/tests/rustdoc-html/reexport/private-mod-override-reexport.rs` is a Rust rustdoc HTML test fixture for re-export rendering, centered on the `private-mod-override-reexport` case.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- mod m1
- mod m2
- struct Foo

Important crate/item attributes include:
- #![crate_name = "foo"]

Compiletest directives are part of the test API:
- //@ count foo/index.html '//a[@class="mod"]' 0

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for re-export rendering, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- pub use m1::*
- use crate::m1::m2

## Integration Points

`sources/rust/tests/rustdoc-html/reexport/private-mod-override-reexport.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/reexport/private-mod-override-reexport.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is re-export rendering; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a re-export rendering fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Visibility changes can leak private items into public docs or suppress items that are intentionally documented under private-item modes. Reexport tests are prone to duplicate entries, lost attributes, doc-hidden leakage, and incorrect canonical paths.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ count foo/index.html '//a[@class="mod"]' 0
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
