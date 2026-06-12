# Research: sources/rust/tests/rustdoc-html/duplicate_impls/impls.rs

## Purpose

This rustdoc HTML fixture checks implementation rendering, implementor lists, inherent and trait impl grouping, hidden impl behavior, and sidebar/index integration.

The file `sources/rust/tests/rustdoc-html/duplicate_impls/impls.rs` is a small Rust crate or auxiliary crate named by `impls` with 13 source lines and 0 rustdoc test directives.

Source comments/doc comments identify the local concern as: just so that `Foo` doesn't show up on `Bar`s sidebar.

## Important APIs/Data Structures

Public surface under test: `function new`, `struct Foo`, `trait Bar`, `module bar`.
Implementation blocks under test: `impl Foo`, `impl bar::Bar for Foo`.
There are no inline `//@` checks; this file is usually consumed as an auxiliary crate by another rustdoc-html test.

## Control Flow

As an auxiliary crate, the file is compiled first and its metadata is consumed by a dependent rustdoc-html fixture; the important behavior is the item graph exported to rustdoc.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- the Rust standard library/prelude plus the rustdoc-html compiletest harness

## Integration Points

It integrates with rustdoc's impl collection, trait implementor pages, sidebar rendering, cross-crate metadata, and generic predicate formatting.

## Risks

Impl tests are sensitive to trait solver output, generic predicate ordering, blanket/negative impl formatting, hidden item filtering, and sidebar deduplication.

## Test/Build Signals

No local `//@` assertions; the build signal is successful compilation as an auxiliary crate and correct behavior in dependent tests.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
