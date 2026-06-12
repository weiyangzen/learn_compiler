# Research: sources/rust/tests/run-make/issue-107495-archive-permissions/rmake.rs

## Purpose
This is the run-make orchestration script for the `issue-107495-archive-permissions` test. It drives compiler, linker, rustdoc, or auxiliary-tool commands to validate the issue 107495 archive permissions scenario rather than defining the scenario payload itself. The file has 28 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `#[cfg(unix)]`; `use std::os::unix::fs::PermissionsExt;`; `use std::path::Path;`

## Important APIs/Data Structures
- function `main`
- function `verify`

## Control Flow
Control starts in `main`, which sequences the test commands in source order. The orchestration uses helpers such as `rustc`, `run`, `run_make_support`, `target` to build, run, and inspect artifacts. Observed outcomes include compares an observed value with an expected value; uses an assertion in the orchestration or test body; runs a produced binary.

## Dependencies
- Rust `use std::os::unix::fs::PermissionsExt`
- Rust `use std::path::Path`
- Rust `use run_make_support::libc`
- Rust `use run_make_support::{rfs, rustc}`
- run-make helper/tool `rustc`
- run-make helper/tool `run`
- run-make helper/tool `run_make_support`
- run-make helper/tool `target`

## Integration Points
Listed sibling integration files: `foo.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
metadata checks rely on crate disambiguators and symbol hashes remaining intentionally distinct. unsafe code or FFI declarations require exact layout and symbol assumptions.

## Test/Build Signals
The primary signal is the success or expected failure of the rmake command sequence. Specific checks found here: compares an observed value with an expected value; uses an assertion in the orchestration or test body; runs a produced binary.
