# Research: sources/rust/compiler/rustc_codegen_gcc/build_system/src/clone_gcc.rs

## Purpose
This file implements a command to clone the Rust GCC fork used for libgccjit work and check out the configured commit.

## Important APIs/Data Structures
`Args` stores `out_path` and `ConfigInfo`. Public API is `run() -> Result<(), String>`. It supports `--out-path`, shared config flags, and `--help`.

## Control Flow
Argument parsing chooses an output directory defaulting to `./gcc`. `run` clones `https://github.com/rust-lang/gcc` unless the directory already exists. On a fresh clone, it reads the GCC commit from `ConfigInfo::get_gcc_commit` and runs `git checkout` in the clone.

## Dependencies
It depends on `ConfigInfo`, `git_clone`, `run_command_with_output`, network access, Git, and `libgccjit.version`.

## Integration Points
This command supports setting up the external GCC/libgccjit source tree expected by the backend project.

## Risks
Existing directories are left untouched, so stale clones will not be updated. Commit lookup depends on correct project path configuration. Network and Git failures propagate as string errors.

## Test/Build Signals
Successful clone plus checkout is the main signal. A later libgccjit build using that clone validates the checked-out commit.
