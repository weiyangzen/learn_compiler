# Research: sources/rust/tests/rustdoc-html/impl/must_implement_one_of.rs

## Purpose

This rustdoc HTML fixture checks implementation rendering, implementor lists, inherent and trait impl grouping, hidden impl behavior, and sidebar/index integration.

The file `sources/rust/tests/rustdoc-html/impl/must_implement_one_of.rs` is a small Rust crate or auxiliary crate named by `must-implement-one-of` with 11 source lines and 1 rustdoc test directives.

Source comments/doc comments identify the local concern as: 'At least one of the `a`, `b` methods is required.$'.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "c"]`, `#![feature(rustc_attrs)]`, `#[rustc_must_implement_one_of(a, b)]`.
Public surface under test: `trait Trait`.
Rustdoc-test directives: matches=1.
Representative checks: `//@ matches c/trait.Trait.html '//*[@class="stab must_implement"]' \`.

## Control Flow

The compiletest runner reads the `//@` directives, builds any requested aux crates, invokes rustdoc with the listed crate attributes/flags, then checks generated HTML with XPath, text, count, snapshot, or negative assertions.

## Dependencies

- unstable feature gate `rustc_attrs`

## Integration Points

It integrates with rustdoc's impl collection, trait implementor pages, sidebar rendering, cross-crate metadata, and generic predicate formatting.

## Risks

Impl tests are sensitive to trait solver output, generic predicate ordering, blanket/negative impl formatting, hidden item filtering, and sidebar deduplication.

## Test/Build Signals

Directive mix: `matches` 1.
Observed generated pages include: `c/trait.Trait.html`.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
