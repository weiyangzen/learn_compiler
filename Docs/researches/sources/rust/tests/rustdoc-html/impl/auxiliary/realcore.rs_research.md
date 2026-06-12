# Research: sources/rust/tests/rustdoc-html/impl/auxiliary/realcore.rs

## Purpose

This rustdoc HTML fixture checks implementation rendering, implementor lists, inherent and trait impl grouping, hidden impl behavior, and sidebar/index integration.

The file `sources/rust/tests/rustdoc-html/impl/auxiliary/realcore.rs` is a small Rust crate or auxiliary crate named by `realcore` with 16 source lines and 0 rustdoc test directives.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "realcore"]`, `#![feature(staged_api)]`, `#![unstable(feature = "extremely_unstable", issue = "none")]`, `#[unstable(feature = "extremely_unstable_foo", issue = "none")]`, `#[unstable(feature = "extremely_unstable_foo", issue = "none")]`, `#[unstable(feature = "extremely_unstable_foo", issue = "none")]`, `#[stable(feature = "faked_deref", since = "1.47.0")]`.
Public surface under test: `struct Foo`, `trait Join`, `trait Deref`.
Implementation blocks under test: `impl Join for Foo`.
There are no inline `//@` checks; this file is usually consumed as an auxiliary crate by another rustdoc-html test.

## Control Flow

As an auxiliary crate, the file is compiled first and its metadata is consumed by a dependent rustdoc-html fixture; the important behavior is the item graph exported to rustdoc.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- unstable feature gate `staged_api`

## Integration Points

It integrates with rustdoc's impl collection, trait implementor pages, sidebar rendering, cross-crate metadata, and generic predicate formatting.

## Risks

Impl tests are sensitive to trait solver output, generic predicate ordering, blanket/negative impl formatting, hidden item filtering, and sidebar deduplication.

## Test/Build Signals

No local `//@` assertions; the build signal is successful compilation as an auxiliary crate and correct behavior in dependent tests.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
