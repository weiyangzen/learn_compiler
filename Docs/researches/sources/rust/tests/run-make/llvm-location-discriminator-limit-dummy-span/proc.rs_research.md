# Research: sources/rust/tests/run-make/llvm-location-discriminator-limit-dummy-span/proc.rs

## Purpose
This Rust crate fixture belongs to the `llvm-location-discriminator-limit-dummy-span` run-make test and supplies Rust code used to exercise the llvm location discriminator limit dummy span behavior under the local rmake script. The file has 7 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `extern crate proc_macro;`; `use proc_macro::TokenStream;`; `#[proc_macro]`

## Important APIs/Data Structures
- function `declare_big_function`
- extern crate `proc_macro`

## Control Flow
Compile-time inclusion macros make file dependencies visible to dep-info or metadata checks.

## Dependencies
- Rust `use proc_macro::TokenStream`
- Rust extern crate `proc_macro`

## Integration Points
Listed sibling integration files: `main.rs`, `other.rs`, `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
