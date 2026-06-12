# Research: sources/rust/tests/run-make/fat-then-thin-lto/rmake.rs

## Purpose
This is the run-make orchestration script for the `fat-then-thin-lto` test. It drives compiler, linker, rustdoc, or auxiliary-tool commands to validate the fat then thin lto scenario rather than defining the scenario payload itself. The file has 25 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `use run_make_support::{dynamic_lib_name, llvm_objdump, rustc};`; `fn main() {`; `rustc().input("lib.rs").opt_level("3").lto("fat").run();`

## Important APIs/Data Structures
- function `main`

## Control Flow
Control starts in `main`, which sequences the test commands in source order. The orchestration uses helpers such as `rustc`, `run`, `run_make_support`, `llvm_objdump`, `dynamic_lib_name` to build, run, and inspect artifacts. Observed outcomes include checks stdout text; checks stdout does not contain a forbidden fragment; inspects LLVM-produced artifacts; contains explicit checking logic; runs a produced binary.

## Dependencies
- Rust `use run_make_support::{dynamic_lib_name, llvm_objdump, rustc}`
- run-make helper/tool `rustc`
- run-make helper/tool `run`
- run-make helper/tool `run_make_support`
- run-make helper/tool `llvm_objdump`
- run-make helper/tool `dynamic_lib_name`

## Integration Points
Listed sibling integration files: `lib.rs`, `main.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
link-time optimization and linker-plugin behavior are sensitive to LLVM version, target support, and object-file format.

## Test/Build Signals
The primary signal is the success or expected failure of the rmake command sequence. Specific checks found here: checks stdout text; checks stdout does not contain a forbidden fragment; inspects LLVM-produced artifacts; contains explicit checking logic; runs a produced binary.
