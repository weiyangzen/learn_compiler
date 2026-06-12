# Research: sources/rust/tests/rustdoc-html/reexport/auxiliary/all-item-types.rs

## Purpose

`sources/rust/tests/rustdoc-html/reexport/auxiliary/all-item-types.rs` is a Rust rustdoc HTML test fixture for re-export rendering, centered on the `all-item-types` case. It is an auxiliary crate or module fixture used by another rustdoc test.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- mod foo_mod
- fn foo_ffn
- static FOO_FSTATIC
- type FooFType
- fn foo_fn
- trait FooTrait
- struct FooStruct
- enum FooEnum

Important crate/item attributes include:
- #![feature(extern_types)]
- #[macro_export]

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The observable control path is the rustdoc pipeline for re-export rendering, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- No explicit imports or auxiliary crate dependencies were found; the fixture depends on rustdoc, compiletest, and the standard/prelude environment.

## Integration Points

`sources/rust/tests/rustdoc-html/reexport/auxiliary/all-item-types.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/reexport/auxiliary/all-item-types.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is re-export rendering; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a re-export rendering fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Reexport tests are prone to duplicate entries, lost attributes, doc-hidden leakage, and incorrect canonical paths.

## Test/Build Signals

The main signal is successful inclusion in the rustdoc-html compiletest suite. A passing run means the fixture documents without unexpected diagnostics and any implicit generated-page expectations still hold.
