# Research: sources/rust/tests/run-make/ls-metadata/rmake.rs

## Purpose
This is the run-make orchestration script for the `ls-metadata` test. It drives compiler, linker, rustdoc, or auxiliary-tool commands to validate the ls metadata scenario rather than defining the scenario payload itself. The file has 16 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `use run_make_support::{rfs, rustc};`; `fn main() {`; `rustc().input("foo.rs").run();`

## Important APIs/Data Structures
- function `main`

## Control Flow
Control starts in `main`, which sequences the test commands in source order. The orchestration uses helpers such as `rustc`, `run`, `run_make_support` to build, run, and inspect artifacts. Observed outcomes include contains explicit checking logic; runs a produced binary.

## Dependencies
- Rust `use run_make_support::{rfs, rustc}`
- run-make helper/tool `rustc`
- run-make helper/tool `run`
- run-make helper/tool `run_make_support`

## Integration Points
Listed sibling integration files: `foo.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
negative tests must distinguish the intended diagnostic from unrelated filesystem or loader failures. metadata checks rely on crate disambiguators and symbol hashes remaining intentionally distinct.

## Test/Build Signals
The primary signal is the success or expected failure of the rmake command sequence. Specific checks found here: contains explicit checking logic; runs a produced binary.
