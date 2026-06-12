# Research: sources/rust/tests/rustdoc-html/intra-doc/extern-crate-only-used-in-link.rs

## Purpose

This rustdoc HTML fixture checks intra-doc link resolution, disambiguation, anchors, associated items, external crates, and cross-crate links.

The file `sources/rust/tests/rustdoc-html/intra-doc/extern-crate-only-used-in-link.rs` is a small Rust crate or auxiliary crate named by `extern-crate-only-used-in-link` with 21 source lines and 13 rustdoc test directives.

Source comments/doc comments identify the local concern as: This test is just a little cursed. / [issue_66159_1::Something] / [`empty`] / [`empty2<x>`].

## Important APIs/Data Structures

Public surface under test: no substantive public API; the file is primarily an auxiliary crate or directive-only regression fixture.
Rustdoc-test directives: aux-build:empty.rs=1, aux-build:empty2.rs=1, aux-build:issue-66159-1.rs=1, aux-crate:priv:empty2=empty2.rs=1, aux-crate:priv:empty=empty.rs=1, aux-crate:priv:issue_66159_1=issue-66159-1.rs=1, build-aux-docs=1, compile-flags:-Z=1, edition:=1, has=4.
Representative checks: `//@ aux-build:issue-66159-1.rs`; `//@ aux-crate:priv:issue_66159_1=issue-66159-1.rs`; `//@ aux-build:empty.rs`; `//@ aux-crate:priv:empty=empty.rs`; `//@ aux-build:empty2.rs`; `//@ aux-crate:priv:empty2=empty2.rs`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

## Dependencies

- `//@ aux-build:issue-66159-1.rs`
- `//@ aux-crate:priv:issue_66159_1=issue-66159-1.rs`
- `//@ aux-build:empty.rs`
- `//@ aux-crate:priv:empty=empty.rs`
- `//@ aux-build:empty2.rs`
- `//@ aux-crate:priv:empty2=empty2.rs`
- `//@ compile-flags:-Z unstable-options`
- `//@ edition: 2018`

## Integration Points

It integrates with rustdoc's link resolver, namespace disambiguators, markdown event stream, generated anchors, and external crate link mapping.

## Risks

Intra-doc link tests are sensitive to namespace disambiguation, generated anchors, title attributes, private-item filtering, and external crate resolution.

## Test/Build Signals

Directive mix: `aux-build:empty.rs` 1, `aux-build:empty2.rs` 1, `aux-build:issue-66159-1.rs` 1, `aux-crate:priv:empty2=empty2.rs` 1, `aux-crate:priv:empty=empty.rs` 1, `aux-crate:priv:issue_66159_1=issue-66159-1.rs` 1, `build-aux-docs` 1, `compile-flags:-Z` 1, `edition:` 1, `has` 4.
Observed generated pages include: `extern_crate_only_used_in_link/index.html`, `../issue_66159_1/struct.Something.html`, `../empty/index.html`, `../empty2/index.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
