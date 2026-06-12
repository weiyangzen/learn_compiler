# Research: sources/rust/tests/rustdoc-html/impl/deduplicate-glob-import-impl-21474.rs

## Purpose

This rustdoc HTML fixture checks implementation rendering, implementor lists, inherent and trait impl grouping, hidden impl behavior, and sidebar/index integration.

The file `sources/rust/tests/rustdoc-html/impl/deduplicate-glob-import-impl-21474.rs` is a small Rust crate or auxiliary crate named by `deduplicate-glob-import-impl-21474` with 15 source lines and 1 rustdoc test directives.

Source comments/doc comments identify the local concern as: https://github.com/rust-lang/rust/issues/21474 / '//*[@id="trait-implementations-list"]//*[@class="impl"]' 1.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name="issue_21474"]`.
Public surface under test: `struct What`, `trait Blah`, `re-export inner::*`.
Implementation blocks under test: `impl super::Blah for super::What`.
Rustdoc-test directives: count=1.
Representative checks: `//@ count issue_21474/struct.What.html \`.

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

Directive mix: `count` 1.
Observed generated pages include: `issue_21474/struct.What.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
