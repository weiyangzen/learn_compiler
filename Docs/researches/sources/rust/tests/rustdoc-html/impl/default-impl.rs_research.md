# Research: sources/rust/tests/rustdoc-html/impl/default-impl.rs

## Purpose

This rustdoc HTML fixture checks implementation rendering, implementor lists, inherent and trait impl grouping, hidden impl behavior, and sidebar/index integration.

The file `sources/rust/tests/rustdoc-html/impl/default-impl.rs` is a small Rust crate or auxiliary crate named by `default-impl` with 10 source lines and 2 rustdoc test directives.

## Important APIs/Data Structures

Public surface under test: `function wut`, `re-export foo::bar`.
Rustdoc-test directives: aux-build:rustdoc-default-impl.rs=1, ignore-cross-compile=1.
Representative checks: `//@ aux-build:rustdoc-default-impl.rs`; `//@ ignore-cross-compile`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

Re-export and extern-crate declarations drive name resolution before rustdoc decides whether to inline, link, hide, or render the imported item.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- `//@ aux-build:rustdoc-default-impl.rs`
- `//@ ignore-cross-compile`
- `extern crate rustdoc_default_impl`

## Integration Points

It integrates with rustdoc's impl collection, trait implementor pages, sidebar rendering, cross-crate metadata, and generic predicate formatting.

## Risks

Impl tests are sensitive to trait solver output, generic predicate ordering, blanket/negative impl formatting, hidden item filtering, and sidebar deduplication.

## Test/Build Signals

Directive mix: `aux-build:rustdoc-default-impl.rs` 1, `ignore-cross-compile` 1.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
