# Research: sources/rust/tests/run-make/include-all-symbols-linking/rmake.rs

## Purpose
This is the run-make orchestration script for the `include-all-symbols-linking` test. It drives compiler, linker, rustdoc, or auxiliary-tool commands to validate the include all symbols linking scenario rather than defining the scenario payload itself. The file has 39 lines and exports stable symbol names, participates in dynamic-library output. Initial content cues: `use run_make_support::{dynamic_lib_name, llvm_objdump, llvm_readobj, rustc, target};`; `fn main() {`; `rustc().crate_type("lib").input("lib.rs").run();`

## Important APIs/Data Structures
- function `main`

## Control Flow
Control starts in `main`, which sequences the test commands in source order. The orchestration uses helpers such as `rustc`, `run`, `run_make_support`, `llvm_objdump`, `llvm_readobj`, `target`, `dynamic_lib_name` to build, run, and inspect artifacts. Observed outcomes include checks stdout text; inspects LLVM-produced artifacts; contains explicit checking logic; runs a produced binary.

## Dependencies
- Rust `use run_make_support::{dynamic_lib_name, llvm_objdump, llvm_readobj, rustc, target}`
- run-make helper/tool `rustc`
- run-make helper/tool `run`
- run-make helper/tool `run_make_support`
- run-make helper/tool `llvm_objdump`
- run-make helper/tool `llvm_readobj`
- run-make helper/tool `target`
- run-make helper/tool `dynamic_lib_name`

## Integration Points
Listed sibling integration files: `lib.rs`, `main.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
linker-facing tests may vary across platforms, linkers, archive tools, and dynamic-library naming conventions.

## Test/Build Signals
The primary signal is the success or expected failure of the rmake command sequence. Specific checks found here: checks stdout text; inspects LLVM-produced artifacts; contains explicit checking logic; runs a produced binary.
