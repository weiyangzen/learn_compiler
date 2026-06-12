# Research: sources/rust/tests/run-make/duplicate-dependency-no-disambiguate/rmake.rs

## Purpose
This is the run-make orchestration script for the `duplicate-dependency-no-disambiguate` test. It drives compiler, linker, rustdoc, or auxiliary-tool commands to validate the duplicate dependency no disambiguate scenario rather than defining the scenario payload itself. The file has 54 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `use run_make_support::{Rustc, cwd, diff, regex, rust_lib_name, rustc};`; `fn rustc_with_common_args() -> Rustc {`; `let mut rustc = rustc();`

## Important APIs/Data Structures
- function `rustc_with_common_args`
- function `main`

## Control Flow
Control starts in `main`, which sequences the test commands in source order. The orchestration uses helpers such as `rustc`, `run`, `run_fail`, `run_make_support`, `diff`, `target` to build, run, and inspect artifacts. Observed outcomes include expects a command or produced binary to fail; runs a produced binary.

## Dependencies
- Rust `use run_make_support::{Rustc, cwd, diff, regex, rust_lib_name, rustc}`
- run-make helper/tool `rustc`
- run-make helper/tool `run`
- run-make helper/tool `run_fail`
- run-make helper/tool `run_make_support`
- run-make helper/tool `diff`
- run-make helper/tool `target`

## Integration Points
Listed sibling integration files: `foo-v1.rs`, `foo-v2.rs`, `main.rs`, `use-foo.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
extern-crate resolution and native ABI tests are sensitive to crate names, metadata, and linker search order. metadata checks rely on crate disambiguators and symbol hashes remaining intentionally distinct. diagnostic assertions can be brittle if wording, spans, or JSON formatting changes.

## Test/Build Signals
The primary signal is the success or expected failure of the rmake command sequence. Specific checks found here: expects a command or produced binary to fail; runs a produced binary.
