# Research: sources/rust/tests/rustdoc-html/inline_cross/auxiliary/assoc-items.rs

## Purpose

This rustdoc HTML fixture checks cross-crate inlining of public items, docs, signatures, impls, macros, and re-exports from auxiliary crates.

The file `sources/rust/tests/rustdoc-html/inline_cross/auxiliary/assoc-items.rs` is a small Rust crate or auxiliary crate named by `assoc-items` with 39 source lines and 0 rustdoc test directives.

Source comments/doc comments identify the local concern as: docs for PrivateConst / docs for PublicConst / docs for private_method / docs for public_method / docs for ConstNoDefault.

## Important APIs/Data Structures

Crate/item attributes: `#![feature(associated_type_defaults)]`.
Public surface under test: `function public_method`, `struct MyStruct`, `trait MyTrait`, `constant PublicConst`.
Implementation blocks under test: `impl MyStruct`, `impl MyTrait for MyStruct`.
There are no inline `//@` checks; this file is usually consumed as an auxiliary crate by another rustdoc-html test.

## Control Flow

As an auxiliary crate, the file is compiled first and its metadata is consumed by a dependent rustdoc-html fixture; the important behavior is the item graph exported to rustdoc.

Impl blocks are collected after type checking and then attached to the relevant item page or implementor list.

## Dependencies

- unstable feature gate `associated_type_defaults`

## Integration Points

It integrates with aux-crate compilation, rustdoc metadata inlining, canonical path selection, and the HTML renderer for imported items.

## Risks

Cross-crate inline tests are sensitive to metadata serialization, aux-crate crate names, visibility, hidden docs, and how rustdoc chooses canonical paths.

## Test/Build Signals

No local `//@` assertions; the build signal is successful compilation as an auxiliary crate and correct behavior in dependent tests.
The practical validation path is the Rust compiletest `rustdoc-html` suite for this file, not a standalone Cargo package build.
