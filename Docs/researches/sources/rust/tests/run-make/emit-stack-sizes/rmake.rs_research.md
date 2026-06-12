# Research: sources/rust/tests/run-make/emit-stack-sizes/rmake.rs

## Purpose
This is the run-make orchestration script for the `emit-stack-sizes` test. It drives compiler, linker, rustdoc, or auxiliary-tool commands to validate the emit stack sizes scenario rather than defining the scenario payload itself. The file has 23 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `use run_make_support::{llvm_readobj, rustc};`; `fn main() {`; `rustc().opt_level("3").arg("-Zemit-stack-sizes").emit("obj").input("foo.rs").run();`

## Important APIs/Data Structures
- function `main`

## Control Flow
Control starts in `main`, which sequences the test commands in source order. The orchestration uses helpers such as `rustc`, `run`, `run_make_support`, `llvm_readobj`, `target` to build, run, and inspect artifacts. Observed outcomes include checks stdout text; inspects LLVM-produced artifacts; contains explicit checking logic; runs a produced binary.

## Dependencies
- Rust `use run_make_support::{llvm_readobj, rustc}`
- run-make helper/tool `rustc`
- run-make helper/tool `run`
- run-make helper/tool `run_make_support`
- run-make helper/tool `llvm_readobj`
- run-make helper/tool `target`

## Integration Points
Listed sibling integration files: `foo.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
emitted artifacts are sensitive to output flavor names, stdout/stderr routing, and temporary output handling. diagnostic assertions can be brittle if wording, spans, or JSON formatting changes.

## Test/Build Signals
The primary signal is the success or expected failure of the rmake command sequence. Specific checks found here: checks stdout text; inspects LLVM-produced artifacts; contains explicit checking logic; runs a produced binary.
