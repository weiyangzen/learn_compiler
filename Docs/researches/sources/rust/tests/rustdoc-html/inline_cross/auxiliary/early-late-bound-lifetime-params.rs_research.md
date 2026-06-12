# Research: sources/rust/tests/rustdoc-html/inline_cross/auxiliary/early-late-bound-lifetime-params.rs

## Purpose

This rustdoc HTML fixture checks cross-crate inlining of public items, docs, signatures, impls, macros, and re-exports from auxiliary crates.

The file `sources/rust/tests/rustdoc-html/inline_cross/auxiliary/early-late-bound-lifetime-params.rs` is a small Rust crate or auxiliary crate named by `early-late-bound-lifetime-params` with 18 source lines and 0 rustdoc test directives.

Source comments/doc comments identify the local concern as: Here, `'a` and `'c` are late-bound and `'b`, `'d`, `T` and `N` are early-bound..

## Important APIs/Data Structures

Public surface under test: `function f`, `struct Ty`.
Implementation blocks under test: `impl Ty`.
There are no inline `//@` checks; this file is usually consumed as an auxiliary crate by another rustdoc-html test.

## Control Flow

As an auxiliary crate, the file is compiled first and its metadata is consumed by a dependent rustdoc-html fixture; the important behavior is the item graph exported to rustdoc.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- the Rust standard library/prelude plus the rustdoc-html compiletest harness

## Integration Points

It integrates with aux-crate compilation, rustdoc metadata inlining, canonical path selection, and the HTML renderer for imported items.

## Risks

Cross-crate inline tests are sensitive to metadata serialization, aux-crate crate names, visibility, hidden docs, and how rustdoc chooses canonical paths.

## Test/Build Signals

No local `//@` assertions; the build signal is successful compilation as an auxiliary crate and correct behavior in dependent tests.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
