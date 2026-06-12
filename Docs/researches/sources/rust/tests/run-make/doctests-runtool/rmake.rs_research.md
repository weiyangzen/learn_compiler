# Research: sources/rust/tests/run-make/doctests-runtool/rmake.rs

## Purpose
This is the run-make orchestration script for the `doctests-runtool` test. It drives compiler, linker, rustdoc, or auxiliary-tool commands to validate the doctests runtool scenario rather than defining the scenario payload itself. The file has 39 lines and touches rustdoc or doctest behavior. Initial content cues: `use std::path::PathBuf;`; `use run_make_support::rfs::{create_dir, remove_dir_all};`; `use run_make_support::{rustc, rustdoc};`

## Important APIs/Data Structures
- function `mkdir`
- function `main`

## Control Flow
Control starts in `main`, which sequences the test commands in source order. The orchestration uses helpers such as `rustc`, `run`, `run_make_support`, `rustdoc`, `host` to build, run, and inspect artifacts. Observed outcomes include drives rustdoc/doctest behavior; runs a produced binary.

## Dependencies
- Rust `use std::path::PathBuf`
- Rust `use run_make_support::rfs::{create_dir, remove_dir_all}`
- Rust `use run_make_support::{rustc, rustdoc}`
- run-make helper/tool `rustc`
- run-make helper/tool `run`
- run-make helper/tool `run_make_support`
- run-make helper/tool `rustdoc`
- run-make helper/tool `host`

## Integration Points
Listed sibling integration files: `runtool.rs`, `t.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
doctest behavior depends on rustdoc harness construction, temporary directories, and output format stability. extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order.

## Test/Build Signals
The primary signal is the success or expected failure of the rmake command sequence. Specific checks found here: drives rustdoc/doctest behavior; runs a produced binary.
