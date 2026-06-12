# Research: sources/rust/tests/run-make/duplicate-dependency-no-disambiguate/main.rs

## Purpose
This Rust binary entry point belongs to the `duplicate-dependency-no-disambiguate` run-make test and supplies Rust code used to exercise the duplicate dependency no disambiguate behavior under the local rmake script. The file has 10 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `#![feature(custom_inner_attributes)]`; `#![rustfmt::skip] // use_foo must be referenced before foo`; `use use_foo as _;`

## Important APIs/Data Structures
- function `main`

## Control Flow
When compiled as a binary, execution starts at `main`.

## Dependencies
- crate/item attribute `#[feature(custom_inner_attributes)]`
- Rust `use use_foo as _`
- Rust `use foo as _`

## Integration Points
Listed sibling integration files: `foo-v1.rs`, `foo-v2.rs`, `rmake.rs`, `use-foo.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
The main risk is that small fixture changes can silently alter what the companion rmake script is testing.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
