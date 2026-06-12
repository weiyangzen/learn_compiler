# Research: sources/rust/tests/run-make/glibc-symbols-x86_64-unknown-linux-gnu/rmake.rs

## Purpose
This is the run-make orchestration script for the `glibc-symbols-x86_64-unknown-linux-gnu` test. It drives compiler, linker, rustdoc, or auxiliary-tool commands to validate the glibc symbols x86_64 unknown linux gnu scenario rather than defining the scenario payload itself. The file has 112 lines and touches dependency-file output. Initial content cues: `use std::path::{Path, PathBuf};`; `use run_make_support::{cmd, llvm_objdump, regex, rustc_path};`; `fn main() {`

## Important APIs/Data Structures
- function `main`
- function `find_dynamic_libs`
- function `check_symbols`
- function `get_glibc_symbols`
- struct `GlibcSymbol`

## Control Flow
Control starts in `main`, which sequences the test commands in source order. The orchestration uses helpers such as `rustc`, `run`, `run_make_support`, `llvm_objdump`, `cmd`, `target` to build, run, and inspect artifacts. Observed outcomes include inspects LLVM-produced artifacts; contains explicit checking logic; runs a produced binary.

## Dependencies
- Rust `use std::path::{Path, PathBuf}`
- Rust `use run_make_support::{cmd, llvm_objdump, regex, rustc_path}`
- run-make helper/tool `rustc`
- run-make helper/tool `run`
- run-make helper/tool `run_make_support`
- run-make helper/tool `llvm_objdump`
- run-make helper/tool `cmd`
- run-make helper/tool `target`

## Integration Points
No other listed files share this directory in this work item. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
debug metadata checks can vary with platform defaults, debuginfo format, and optimization level. negative tests must distinguish the intended diagnostic from unrelated filesystem or loader failures.

## Test/Build Signals
The primary signal is the success or expected failure of the rmake command sequence. Specific checks found here: inspects LLVM-produced artifacts; contains explicit checking logic; runs a produced binary.
