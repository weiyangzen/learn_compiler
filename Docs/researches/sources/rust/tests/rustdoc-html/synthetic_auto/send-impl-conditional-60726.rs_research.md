# Research: sources/rust/tests/rustdoc-html/synthetic_auto/send-impl-conditional-60726.rs

## Purpose

`sources/rust/tests/rustdoc-html/synthetic_auto/send-impl-conditional-60726.rs` is a Rust rustdoc HTML test fixture for synthetic auto-trait rendering, centered on the `send-impl-conditional-60726` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- struct True
- struct False
- trait InterfaceType
- type Send
- struct FooInterface
- impl
- type Send
- struct DynTrait

Important crate/item attributes include:
- #![crate_name="foo"]

Compiletest directives are part of the test API:
- //@ has foo/struct.IntoIter.html
- //@ has - '//*[@id="synthetic-implementations-list"]//*[@class="impl"]//h3[@class="code-header"]' \
- //@ has - '//*[@id="synthetic-implementations-list"]//*[@class="impl"]//h3[@class="code-header"]' \

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for synthetic auto-trait rendering, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- use std::marker::PhantomData

## Integration Points

`sources/rust/tests/rustdoc-html/synthetic_auto/send-impl-conditional-60726.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/synthetic_auto/send-impl-conditional-60726.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is synthetic auto-trait rendering; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a synthetic auto-trait rendering fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ has foo/struct.IntoIter.html
- //@ has - '//*[@id="synthetic-implementations-list"]//*[@class="impl"]//h3[@class="code-header"]' \
- //@ has - '//*[@id="synthetic-implementations-list"]//*[@class="impl"]//h3[@class="code-header"]' \
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
