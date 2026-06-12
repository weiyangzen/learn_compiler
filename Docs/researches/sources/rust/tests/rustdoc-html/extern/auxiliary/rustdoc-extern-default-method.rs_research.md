# Research: sources/rust/tests/rustdoc-html/extern/auxiliary/rustdoc-extern-default-method.rs

## Purpose

This rustdoc HTML fixture checks how rustdoc renders, links, hides, and titles items that come from external or auxiliary crates.

The file `sources/rust/tests/rustdoc-html/extern/auxiliary/rustdoc-extern-default-method.rs` is a small Rust crate or auxiliary crate named by `rustdoc-extern-default-method` with 12 source lines and 0 rustdoc test directives.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_type="lib"]`.
Public surface under test: `struct Struct`, `trait Trait`.
Implementation blocks under test: `impl Trait for Struct`.
There are no inline `//@` checks; this file is usually consumed as an auxiliary crate by another rustdoc-html test.

## Control Flow

As an auxiliary crate, the file is compiled first and its metadata is consumed by a dependent rustdoc-html fixture; the important behavior is the item graph exported to rustdoc.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- the Rust standard library/prelude plus the rustdoc-html compiletest harness

## Integration Points

It integrates with aux-build crates, rustdoc metadata loading, external URL generation, re-export pages, and hidden-item filtering.

## Risks

External linking tests are sensitive to aux-crate build order, crate-name aliases, `html_root_url`, `--extern-html-root-url`, and no-inline decisions.

## Test/Build Signals

No local `//@` assertions; the build signal is successful compilation as an auxiliary crate and correct behavior in dependent tests.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
