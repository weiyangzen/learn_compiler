# Research: sources/rust/tests/rustdoc-html/impl/foreign-implementors-js-43701.rs

## Purpose

This rustdoc HTML fixture checks implementation rendering, implementor lists, inherent and trait impl grouping, hidden impl behavior, and sidebar/index integration.

The file `sources/rust/tests/rustdoc-html/impl/foreign-implementors-js-43701.rs` is a small Rust crate or auxiliary crate named by `foreign-implementors-js-43701` with 7 source lines and 1 rustdoc test directives.

Source comments/doc comments identify the local concern as: https://github.com/rust-lang/rust/issues/43701.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "foo"]`.
Public surface under test: `re-export std::vec::Vec`.
Rustdoc-test directives: !has=1.
Representative checks: `//@ !has trait.impl/core/clone/trait.Clone.js`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- the Rust standard library/prelude plus the rustdoc-html compiletest harness

## Integration Points

It integrates with rustdoc's impl collection, trait implementor pages, sidebar rendering, cross-crate metadata, and generic predicate formatting.

## Risks

Impl tests are sensitive to trait solver output, generic predicate ordering, blanket/negative impl formatting, hidden item filtering, and sidebar deduplication.

## Test/Build Signals

Directive mix: `!has` 1.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
