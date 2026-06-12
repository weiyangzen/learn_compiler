# Research: sources/rust/tests/rustdoc-html/enum/auxiliary/enum-variant.rs

## Purpose

This rustdoc HTML fixture focuses on enum and variant rendering, including headings, discriminants, hidden fields, non-exhaustive markers, and re-exported variant shapes.

The file `sources/rust/tests/rustdoc-html/enum/auxiliary/enum-variant.rs` is a small Rust crate or auxiliary crate named by `enum-variant` with 49 source lines and 0 rustdoc test directives.

## Important APIs/Data Structures

Crate/item attributes: `#![crate_name = "bar"]`, `#[repr(u32)]`, `#[repr(C)]`, `#[repr(C)]`, `#[repr(u32)]`, `#[repr(u32)]`.
Public surface under test: `enum E`, `enum F`, `enum G`, `enum H`, `enum N`, `enum O`, `enum P`, `enum Q`.
There are no inline `//@` checks; this file is usually consumed as an auxiliary crate by another rustdoc-html test.

## Control Flow

As an auxiliary crate, the file is compiled first and its metadata is consumed by a dependent rustdoc-html fixture; the important behavior is the item graph exported to rustdoc.

## Dependencies

- the Rust standard library/prelude plus the rustdoc-html compiletest harness

## Integration Points

It integrates with enum page generation, variant sections, field rendering, search/sidebar data, and compiletest XPath/snapshot checks.

## Risks

Enum pages are sensitive to exact HTML section ids, variant field visibility, discriminant formatting, and hidden/non-exhaustive annotations.

## Test/Build Signals

No local `//@` assertions; the build signal is successful compilation as an auxiliary crate and correct behavior in dependent tests.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
