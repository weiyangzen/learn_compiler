# Research: sources/rust/tests/rustdoc-html/macro/proc-macro.rs

## Purpose

`sources/rust/tests/rustdoc-html/macro/proc-macro.rs` is a Rust rustdoc HTML test fixture for macro documentation, centered on the `proc-macro` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics. Doc comments in the fixture are part of the observable rustdoc output.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- fn some_proc_macro
- fn some_proc_attr
- fn some_derive
- mod foo

Important crate/item attributes include:
- #![crate_type="proc-macro"]
- #![crate_name="some_macros"]
- #[proc_macro]
- #[proc_macro_attribute]
- #[proc_macro_derive(SomeDerive)]

Representative documentation payload:
- include a link to [some_proc_macro!] to make sure it works.
- a proc-macro that swallows its input and does nothing.
- a proc-macro attribute that passes its item through verbatim.
- a derive attribute that adds nothing to its input.

Compiletest directives are part of the test API:
- //@ force-host
- //@ no-prefer-dynamic
- //@ compile-flags: --crate-type proc-macro --document-private-items
- //@ has some_macros/index.html
- //@ has - '//a/[@href="attr.some_proc_attr.html"]' 'some_proc_attr'
- //@ has some_macros/index.html
- //@ has - '//h2' 'Macros'
- //@ has - '//h2' 'Attribute Macros'

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for macro documentation, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- extern crate proc_macro
- use proc_macro::TokenStream
- pub use some_proc_macro
- pub use some_proc_attr
- pub use some_derive

## Integration Points

`sources/rust/tests/rustdoc-html/macro/proc-macro.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/macro/proc-macro.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is macro documentation; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a macro documentation fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Macro expansion order and hygiene are central risks; changing exported names or generated items can invalidate both documentation and source-link assertions. Doc comment wording, markdown normalization, or heading generation may be part of the expected output.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ force-host
- //@ no-prefer-dynamic
- //@ compile-flags: --crate-type proc-macro --document-private-items
- //@ has some_macros/index.html
- //@ has - '//a/[@href="attr.some_proc_attr.html"]' 'some_proc_attr'
- //@ has some_macros/index.html
- //@ has - '//h2' 'Macros'
- //@ has - '//h2' 'Attribute Macros'
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
