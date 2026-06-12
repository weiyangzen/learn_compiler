# Research: sources/rust/tests/run-make/mingw-export-call-convention/rmake.rs

## Purpose
This is the run-make orchestration script for the `mingw-export-call-convention` test. It drives compiler, linker, rustdoc, or auxiliary-tool commands to validate the mingw export call convention scenario rather than defining the scenario payload itself. The file has 13 lines and touches dependency-file output. Initial content cues: `use run_make_support::{llvm_readobj, rustc};`; `fn main() {`; `rustc().input("foo.rs").run();`

## Important APIs/Data Structures
- function `main`

## Control Flow
Control starts in `main`, which sequences the test commands in source order. The orchestration uses helpers such as `rustc`, `run`, `run_make_support`, `llvm_readobj` to build, run, and inspect artifacts. Observed outcomes include checks stdout text; inspects LLVM-produced artifacts; contains explicit checking logic; runs a produced binary.

## Dependencies
- Rust `use run_make_support::{llvm_readobj, rustc}`
- run-make helper/tool `rustc`
- run-make helper/tool `run`
- run-make helper/tool `run_make_support`
- run-make helper/tool `llvm_readobj`

## Integration Points
Listed sibling integration files: `foo.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
The main risk is that small fixture changes can silently alter what the companion rmake script is testing.

## Test/Build Signals
The primary signal is the success or expected failure of the rmake command sequence. Specific checks found here: checks stdout text; inspects LLVM-produced artifacts; contains explicit checking logic; runs a produced binary.
