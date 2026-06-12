# Research: sources/rust/tests/rustdoc-html/private/private-type-alias.rs

## Purpose

`sources/rust/tests/rustdoc-html/private/private-type-alias.rs` is a Rust rustdoc HTML test fixture for private item visibility, centered on the `private-type-alias` case. Inline compiletest directives describe the expected generated HTML, source links, search index data, or diagnostics.

## Important APIs/Data Structures

Declared Rust items observed in the fixture:
- type MyResultPriv
- type MyResultPub
- fn get_result_priv
- fn get_result_pub
- type PubRecursive
- type PrivRecursive3
- type PrivRecursive2
- type PrivRecursive1

Compiletest directives are part of the test API:
- //@ has private_type_alias/fn.get_result_priv.html '//pre' 'Result<u8, u16>'
- //@ has private_type_alias/fn.get_result_pub.html '//pre' 'MyResultPub<u32>'
- //@ has private_type_alias/fn.get_result_recursive.html '//pre' '(u8, PubRecursive)'
- //@ has private_type_alias/fn.get_lifetime_priv.html '//pre' "&'static isize"

## Control Flow

Compiletest feeds this crate to rustdoc using the file-local `//@` directives. Rustdoc parses the declared items, expands macros where applicable, resolves links/imports/impls, and emits crate HTML plus support data. The listed checks then assert selected HTML fragments, paths, counts, or generated side files for the target case. The observable control path is the rustdoc pipeline for private item visibility, not runtime execution of a binary.

## Dependencies

Dependencies and imports visible in the fixture:
- No explicit imports or auxiliary crate dependencies were found; the fixture depends on rustdoc, compiletest, and the standard/prelude environment.

## Integration Points

`sources/rust/tests/rustdoc-html/private/private-type-alias.rs` integrates with the Rust repository's `rustdoc-html` test suite. The report target is `Docs/researches/sources/rust/tests/rustdoc-html/private/private-type-alias.rs_research.md`, while the source file itself is the authoritative fixture used by compiletest. Category-level integration is private item visibility; neighboring files in the same directory usually exercise adjacent rustdoc regressions.

## Risks

Because this is a private item visibility fixture, small changes in rustdoc item classification, URL generation, CSS class names, or HTML structure can break expectations even when Rust code still compiles. Visibility changes can leak private items into public docs or suppress items that are intentionally documented under private-item modes.

## Test/Build Signals

Primary signals are the file-local rustdoc/compiletest directives:
- //@ has private_type_alias/fn.get_result_priv.html '//pre' 'Result<u8, u16>'
- //@ has private_type_alias/fn.get_result_pub.html '//pre' 'MyResultPub<u32>'
- //@ has private_type_alias/fn.get_result_recursive.html '//pre' '(u8, PubRecursive)'
- //@ has private_type_alias/fn.get_lifetime_priv.html '//pre' "&'static isize"
A passing run means rustdoc produced the expected HTML, source pages, redirects, diagnostics, or search-index artifacts for this fixture.
