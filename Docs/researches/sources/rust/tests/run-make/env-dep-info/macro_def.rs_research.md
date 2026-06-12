# Research: sources/rust/tests/run-make/env-dep-info/macro_def.rs

## Purpose
This Rust crate fixture belongs to the `env-dep-info` run-make test and supplies Rust code used to exercise the env dep info behavior under the local rmake script. The file has 12 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `#![feature(proc_macro_tracked_env)]`; `#![crate_type = "proc-macro"]`; `extern crate proc_macro;`

## Important APIs/Data Structures
- function `access_env_vars`
- extern crate `proc_macro`

## Control Flow
The file is mostly declarative: its public items and crate attributes are consumed by the companion rmake script or downstream fixture crates.

## Dependencies
- crate/item attribute `#[feature(proc_macro_tracked_env)]`
- crate/item attribute `#[crate_type = "proc-macro"]`
- Rust `use proc_macro::*`
- Rust extern crate `proc_macro`
- run-make helper/tool `env_var`

## Integration Points
Listed sibling integration files: `macro_use.rs`, `main.rs`, `rmake.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
dependency output is path-sensitive, especially with escaped spaces, generated files, and error paths. extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order.

## Test/Build Signals
The file has no standalone build signal; it is compiled, linked, or inspected by the sibling `rmake.rs` workflow.
