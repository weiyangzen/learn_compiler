# Research: sources/rust/tests/run-make/cross-lang-lto/rmake.rs

## Purpose
This is the run-make orchestration script for the `cross-lang-lto` test. It drives compiler, linker, rustdoc, or auxiliary-tool commands to validate the cross lang lto scenario rather than defining the scenario payload itself. The file has 117 lines and participates in static-library output, participates in dynamic-library output, touches dependency-file output. Initial content cues: `use std::path::PathBuf;`; `use run_make_support::{`; `cwd, has_extension, has_prefix, llvm_ar, llvm_bcanalyzer, path, rfs, rust_lib_name, rustc,`

## Important APIs/Data Structures
- function `main`
- function `check_bitcode`
- struct `LibBuild`

## Control Flow
Control starts in `main`, which sequences the test commands in source order. The orchestration uses helpers such as `rustc`, `run`, `run_make_support`, `llvm_ar`, `target`, `static_lib_name` to build, run, and inspect artifacts. Observed outcomes include uses an assertion in the orchestration or test body; inspects LLVM-produced artifacts; contains explicit checking logic; runs a produced binary.

## Dependencies
- Rust `use std::path::PathBuf`
- Rust `use run_make_support::{ cwd, has_extension, has_prefix, llvm_ar, llvm_bcanalyzer, path, rfs, rust_lib_name, rus...`
- run-make helper/tool `rustc`
- run-make helper/tool `run`
- run-make helper/tool `run_make_support`
- run-make helper/tool `llvm_ar`
- run-make helper/tool `target`
- run-make helper/tool `static_lib_name`

## Integration Points
Listed sibling integration files: `lib.rs`, `main.rs`. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
link-time optimization and linker-plugin behavior are sensitive to LLVM version, target support, and object-file format. cross-language calls depend on matching symbol names, calling conventions, and native object compatibility. linker-facing tests may vary across platforms, linkers, archive tools, and dynamic-library naming conventions. emitted artifacts are sensitive to output flavor names, stdout/stderr routing, and temporary output handling.

## Test/Build Signals
The primary signal is the success or expected failure of the rmake command sequence. Specific checks found here: uses an assertion in the orchestration or test body; inspects LLVM-produced artifacts; contains explicit checking logic; runs a produced binary.
