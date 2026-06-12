# Research: sources/rust/tests/rustdoc-html/impl/method-link-foreign-trait-impl-17476.rs

## Purpose

This rustdoc HTML fixture checks implementation rendering, implementor lists, inherent and trait impl grouping, hidden impl behavior, and sidebar/index integration.

The file `sources/rust/tests/rustdoc-html/impl/method-link-foreign-trait-impl-17476.rs` is a small Rust crate or auxiliary crate named by `method-link-foreign-trait-impl-17476` with 15 source lines and 3 rustdoc test directives.

Source comments/doc comments identify the local concern as: https://github.com/rust-lang/rust/issues/17476 / '//*[@href="http://example.com/issue_17476/trait.Foo.html#method.foo"]' \.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name="issue_17476"]`.
Public surface under test: `struct Foo`.
Implementation blocks under test: `impl issue_17476::Foo for Foo`.
Rustdoc-test directives: aux-build:issue-17476.rs=1, has=1, ignore-cross-compile=1.
Representative checks: `//@ aux-build:issue-17476.rs`; `//@ ignore-cross-compile`; `//@ has issue_17476/struct.Foo.html \`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- `//@ aux-build:issue-17476.rs`
- `//@ ignore-cross-compile`
- `extern crate issue_17476`

## Integration Points

It integrates with rustdoc's impl collection, trait implementor pages, sidebar rendering, cross-crate metadata, and generic predicate formatting.

## Risks

Impl tests are sensitive to trait solver output, generic predicate ordering, blanket/negative impl formatting, hidden item filtering, and sidebar deduplication.

## Test/Build Signals

Directive mix: `aux-build:issue-17476.rs` 1, `has` 1, `ignore-cross-compile` 1.
Observed generated pages include: `issue_17476/struct.Foo.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
