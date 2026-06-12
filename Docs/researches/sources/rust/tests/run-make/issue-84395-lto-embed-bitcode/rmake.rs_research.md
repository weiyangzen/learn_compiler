# Research: sources/rust/tests/run-make/issue-84395-lto-embed-bitcode/rmake.rs

## Purpose
This is the run-make orchestration script for the `issue-84395-lto-embed-bitcode` test. It drives compiler, linker, rustdoc, or auxiliary-tool commands to validate the issue 84395 lto embed bitcode scenario rather than defining the scenario payload itself. The file has 27 lines and touches dependency-file output. Initial content cues: `use run_make_support::{env_var, llvm_dis, llvm_objcopy, rustc};`; `fn main() {`; `rustc()`

## Important APIs/Data Structures
- function `main`

## Control Flow
Control starts in `main`, which sequences the test commands in source order. The orchestration uses helpers such as `rustc`, `run`, `run_make_support`, `env_var` to build, run, and inspect artifacts. Observed outcomes include inspects LLVM-produced artifacts; runs a produced binary.

## Dependencies
- Rust `use run_make_support::{env_var, llvm_dis, llvm_objcopy, rustc}`
- run-make helper/tool `rustc`
- run-make helper/tool `run`
- run-make helper/tool `run_make_support`
- run-make helper/tool `env_var`

## Integration Points
Listed sibling integration files: `test.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
link-time optimization and linker-plugin behavior are sensitive to LLVM version, target support, and object-file format. linker-facing tests may vary across platforms, linkers, archive tools, and dynamic-library naming conventions.

## Test/Build Signals
The primary signal is the success or expected failure of the rmake command sequence. Specific checks found here: inspects LLVM-produced artifacts; runs a produced binary.
