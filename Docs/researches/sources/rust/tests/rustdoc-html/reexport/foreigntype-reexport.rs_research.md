# Research: sources/rust/tests/rustdoc-html/reexport/foreigntype-reexport.rs

## Purpose

`sources/rust/tests/rustdoc-html/reexport/foreigntype-reexport.rs` is a Rust rustdoc HTML test fixture for re-export rendering, centered on the `foreigntype-reexport` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics. Doc comments in the fixture are part of the observable rustdoc output.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- mod sub
- type C2
- fn f2
- static K
- mod sub2
- type C
- fn f
- static K3

Important crate/item attributes include:
- #![feature(extern_types)]

Representative documentation payload:
- Another extern type.

Compiletest directives are part of the test API:
- //@ has foreigntype_reexport/sub2/foreigntype.C.html
- //@ has foreigntype_reexport/sub2/fn.f.html
- //@ has foreigntype_reexport/sub2/static.K3.html
- //@ has foreigntype_reexport/foreigntype.C2.html
- //@ has foreigntype_reexport/fn.f2.html
- //@ has foreigntype_reexport/static.K2.html
- //@ has foreigntype_reexport/index.html '//a[@class="foreigntype"]' 'C2'
- //@ has foreigntype_reexport/index.html '//a[@class="fn"]' 'f2'

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for re-export rendering, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- pub use self::sub::{f2, C2, K as K2}
- pub use self::sub2::{f as f3, C as C3, K3}
- pub use self::sub3::*

## Integration Points

`sources/rust/tests/rustdoc-html/reexport/foreigntype-reexport.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/reexport/foreigntype-reexport.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is re-export rendering; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a re-export rendering fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Reexport tests are prone to duplicate entries, lost attributes, doc-hidden leakage, and incorrect canonical paths. Doc comment wording, markdown normalization, or heading generation may be part of the expected output.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ has foreigntype_reexport/sub2/foreigntype.C.html
- //@ has foreigntype_reexport/sub2/fn.f.html
- //@ has foreigntype_reexport/sub2/static.K3.html
- //@ has foreigntype_reexport/foreigntype.C2.html
- //@ has foreigntype_reexport/fn.f2.html
- //@ has foreigntype_reexport/static.K2.html
- //@ has foreigntype_reexport/index.html '//a[@class="foreigntype"]' 'C2'
- //@ has foreigntype_reexport/index.html '//a[@class="fn"]' 'f2'
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
