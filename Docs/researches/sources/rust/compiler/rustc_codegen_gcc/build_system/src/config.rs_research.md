# Research: sources/rust/compiler/rustc_codegen_gcc/build_system/src/config.rs

## Purpose
This file centralizes build-system configuration parsing, libgccjit discovery/download, target setup, and rustc command environment construction.

## Important APIs/Data Structures
`Channel` distinguishes debug and release. `ConfigFile` parses `config.toml` keys `gcc-path` and `download-gccjit`. `ConfigInfo` stores target triples, rustc command, sysroot/backend paths, GCC path, feature flags, and mode switches. Key methods include `parse_argument`, `get_gcc_commit`, `setup_gcc_path`, `setup`, and `show_usage`.

## Control Flow
Shared command-line flags update `ConfigInfo`. Config file parsing validates keys and canonicalizes GCC paths. `setup_gcc_path` prefers explicit `--gcc-path`, then config, and can download libgccjit. `setup` fills environment variables, computes host/target triples, linker flags, backend/sysroot paths, `RUSTFLAGS`, `PATH`, and the rustc command vector.

## Dependencies
It depends on `boml`, filesystem APIs, environment variables, helper utilities for command execution, OS detection, rustc version parsing, symlink creation, and curl/PowerShell for downloads.

## Integration Points
Most build-system subcommands embed `ConfigInfo` to share flags and backend/sysroot setup. CI config files and `./y.sh build/test/cargo/rustc` behavior rely on this module.

## Risks
Config parsing rejects unknown keys and requires either a GCC path or download flag. Prebuilt libgccjit download only supports Linux x86_64. Cross-target setup assumes a `${target_triple}-gcc` linker. The PATH prepending is hard-coded for `/opt/gcc` and m68k tools.

## Test/Build Signals
Unit tests in the build-system, `./y.sh info`, `./y.sh build`, cross-target CI, and download-based stdarch CI all validate this file. Failures commonly present as config parse errors, missing libgccjit, incorrect `RUSTFLAGS`, or unsupported OS errors.
