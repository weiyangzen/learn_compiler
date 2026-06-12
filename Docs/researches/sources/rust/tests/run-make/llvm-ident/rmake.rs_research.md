# Research: sources/rust/tests/run-make/llvm-ident/rmake.rs

## Purpose
This is the run-make orchestration script for the `llvm-ident` test. It drives compiler, linker, rustdoc, or auxiliary-tool commands to validate the llvm ident scenario rather than defining the scenario payload itself. The file has 35 lines and keeps the fixture scoped to the local run-make scenario. Initial content cues: `use run_make_support::llvm::llvm_bin_dir;`; `use run_make_support::{`; `cmd, env_var, has_extension, llvm_filecheck, rustc, shallow_find_files, source_root,`

## Important APIs/Data Structures
- function `main`

## Control Flow
Control starts in `main`, which sequences the test commands in source order. The orchestration uses helpers such as `rustc`, `run`, `run_make_support`, `llvm_filecheck`, `cmd`, `env_var`, `target` to build, run, and inspect artifacts. Observed outcomes include inspects LLVM-produced artifacts; contains explicit checking logic; runs a produced binary.

## Dependencies
- Rust `use run_make_support::llvm::llvm_bin_dir`
- Rust `use run_make_support::{ cmd, env_var, has_extension, llvm_filecheck, rustc, shallow_find_files, source_root, }`
- run-make helper/tool `rustc`
- run-make helper/tool `run`
- run-make helper/tool `run_make_support`
- run-make helper/tool `llvm_filecheck`
- run-make helper/tool `cmd`
- run-make helper/tool `env_var`
- run-make helper/tool `target`

## Integration Points
No other listed files share this directory in this work item. The path itself is significant because run-make tests conventionally resolve inputs and expected outputs relative to the test directory, and generated artifacts are named from these fixture filenames.

## Risks
link-time optimization and linker-plugin behavior are sensitive to LLVM version, target support, and object-file format. linker-facing tests may vary across platforms, linkers, archive tools, and dynamic-library naming conventions. emitted artifacts are sensitive to output flavor names, stdout/stderr routing, and temporary output handling. metadata checks rely on crate disambiguators and symbol hashes remaining intentionally distinct.

## Test/Build Signals
The primary signal is the success or expected failure of the rmake command sequence. Specific checks found here: inspects LLVM-produced artifacts; contains explicit checking logic; runs a produced binary.
