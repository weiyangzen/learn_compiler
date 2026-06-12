# Research: sources/rust/tests/rustdoc-html/intra-doc/non-path-primitives.rs

## Purpose

`sources/rust/tests/rustdoc-html/intra-doc/non-path-primitives.rs` is a Rust rustdoc HTML test fixture for intra-doc link resolution, centered on the `non-path-primitives` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics. Doc comments in the fixture are part of the observable rustdoc output.

## Important APIs/Data Structures

Important crate/item attributes include:
- #![crate_name = "foo"]
- #![feature(intra_doc_pointers)]
- #![deny(rustdoc::broken_intra_doc_links)]

Representative documentation payload:
- [slice::rotate_left]
- [array::map]
- [owned str][str]
- [str ref][&str]
- [str::is_empty]
- [&str::len]
- [pointer::is_null]
- [*const::is_null]

Compiletest directives are part of the test API:
- //@ has foo/index.html '//a[@href="{{channel}}/std/primitive.slice.html#method.rotate_left"]' 'slice::rotate_left'
- //@ has - '//a[@href="{{channel}}/std/primitive.array.html#method.map"]' 'array::map'
- //@ has - '//a[@href="{{channel}}/std/primitive.str.html"]' 'owned str'
- //@ has - '//a[@href="{{channel}}/std/primitive.str.html"]' 'str ref'
- //@ has - '//a[@href="{{channel}}/std/primitive.str.html#method.is_empty"]' 'str::is_empty'
- //@ has - '//a[@href="{{channel}}/std/primitive.str.html#method.len"]' '&str::len'
- //@ has - '//a[@href="{{channel}}/std/primitive.pointer.html#method.is_null"]' 'pointer::is_null'
- //@ has - '//a[@href="{{channel}}/std/primitive.pointer.html#method.is_null"]' '*const::is_null'

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. The fixture relies mostly on attributes, comments, or compile flags rather than a large item graph. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for intra-doc link resolution, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- No explicit imports or auxiliary crate dependencies were found; the fixture depends on rustdoc, compiletest, and the standard/prelude environment.

## Integration Points

`sources/rust/tests/rustdoc-html/intra-doc/non-path-primitives.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/intra-doc/non-path-primitives.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is intra-doc link resolution; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a intra-doc link resolution fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Intra-doc links are sensitive to namespace disambiguation, primitive lookup, self paths, reexports, and private items. Doc comment wording, markdown normalization, or heading generation may be part of the expected output.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ has foo/index.html '//a[@href="{{channel}}/std/primitive.slice.html#method.rotate_left"]' 'slice::rotate_left'
- //@ has - '//a[@href="{{channel}}/std/primitive.array.html#method.map"]' 'array::map'
- //@ has - '//a[@href="{{channel}}/std/primitive.str.html"]' 'owned str'
- //@ has - '//a[@href="{{channel}}/std/primitive.str.html"]' 'str ref'
- //@ has - '//a[@href="{{channel}}/std/primitive.str.html#method.is_empty"]' 'str::is_empty'
- //@ has - '//a[@href="{{channel}}/std/primitive.str.html#method.len"]' '&str::len'
- //@ has - '//a[@href="{{channel}}/std/primitive.pointer.html#method.is_null"]' 'pointer::is_null'
- //@ has - '//a[@href="{{channel}}/std/primitive.pointer.html#method.is_null"]' '*const::is_null'
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
