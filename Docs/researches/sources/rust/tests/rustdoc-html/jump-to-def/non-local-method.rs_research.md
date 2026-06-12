# Research: sources/rust/tests/rustdoc-html/jump-to-def/non-local-method.rs

## Purpose

`sources/rust/tests/rustdoc-html/jump-to-def/non-local-method.rs` is a Rust rustdoc HTML test fixture for jump-to-definition markup, centered on the `non-local-method` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- fn bar2
- fn bar
- fn extern_call
- fn macro_call
- fn variant
- fn local_private

Important crate/item attributes include:
- #![crate_name = "foo"]

Compiletest directives are part of the test API:
- //@ compile-flags: -Zunstable-options --generate-link-to-definition
- //@ has 'src/foo/non-local-method.rs.html'
- //@ has - '//a[@href="{{channel}}/alloc/boxed/struct.Box.html"]' 'std::boxed::Box'
- //@ has - '//a[@href="{{channel}}/std/io/trait.Read.html"]' 'std::io::Read'
- //@ has - '//a[@href="{{channel}}/std/io/index.html"]' 'std::io'
- //@ has - '//a[@href="{{channel}}/std/process/fn.exit.html"]' 'std::process::exit'
- //@ has - '//a[@href="{{channel}}/std/io/trait.Read.html#tymethod.read"]' 'read'
- //@ has - '//a[@href="{{channel}}/alloc/boxed/struct.Box.html"]' 'Box'

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for jump-to-definition markup, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- use std::boxed::Box
- use std::io::Read
- use std::io
- use std::process::exit
- use std::cmp::Ordering
- use std::marker::PhantomData

## Integration Points

`sources/rust/tests/rustdoc-html/jump-to-def/non-local-method.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/jump-to-def/non-local-method.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is jump-to-definition markup; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a jump-to-definition markup fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ compile-flags: -Zunstable-options --generate-link-to-definition
- //@ has 'src/foo/non-local-method.rs.html'
- //@ has - '//a[@href="{{channel}}/alloc/boxed/struct.Box.html"]' 'std::boxed::Box'
- //@ has - '//a[@href="{{channel}}/std/io/trait.Read.html"]' 'std::io::Read'
- //@ has - '//a[@href="{{channel}}/std/io/index.html"]' 'std::io'
- //@ has - '//a[@href="{{channel}}/std/process/fn.exit.html"]' 'std::process::exit'
- //@ has - '//a[@href="{{channel}}/std/io/trait.Read.html#tymethod.read"]' 'read'
- //@ has - '//a[@href="{{channel}}/alloc/boxed/struct.Box.html"]' 'Box'
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
