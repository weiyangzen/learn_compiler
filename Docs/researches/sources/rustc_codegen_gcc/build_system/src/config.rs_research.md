# Research: sources/rustc_codegen_gcc/build_system/src/config.rs

## Purpose
This file centralizes build-system configuration for `rustc_codegen_gcc`. It parses command-line options and `config.toml`, discovers rustc/host/target details, chooses the codegen backend and sysroot paths, configures environment variables, and optionally downloads a matching prebuilt `libgccjit.so`.

## Important APIs/Data Structures
`Channel` represents debug or release backend builds and exposes `as_str()`. `ConfigFile` stores `gcc-path` and `download-gccjit` values parsed with `boml`. `ConfigInfo` is the main runtime configuration object: target/host triples, rustc command vector, cargo output directory, dylib extension, sysroot/backend paths, feature flags, panic mode flags, optional backend override, optional `cg_gcc_path`, and `no_download`. Its core methods are `parse_argument`, `setup_gcc_path`, `setup`, `compute_path`, `rustc_command_vec`, and `get_gcc_commit`.

## Control Flow
CLI consumers call `ConfigInfo::parse_argument` while scanning arguments, then call `setup_gcc_path` or `setup`. `setup_gcc_path` first honors explicit `--gcc-path`, otherwise reads `config.toml`; if `download-gccjit = true`, it calls `download_gccjit_if_needed`, which reads `libgccjit.version`, creates `build/libgccjit/<commit>`, downloads `libgccjit.so` when absent, and creates the `.so.0` symlink. `setup` fills `CARGO_INCREMENTAL`, `GCC_PATH`, target directory, OS dylib extension, host/target triples, cross-linker flags, `RUSTFLAGS`, `RUSTC_LOG`, `PATH`, and the canonical `rustc_command`.

## Dependencies
It depends on `boml` for TOML parsing and on utility helpers for directories, symlinks, OS/sysroot discovery, rustc version parsing, shell-style argument splitting, and command execution. It also depends on `curl` or PowerShell for downloads and on `uname`/`rustc -vV` behavior through `utils`.

## Integration Points
The build, test, cargo, rustc, and info commands all consume `ConfigInfo`. The computed `RUSTFLAGS` inject `--sysroot` and `-Zcodegen-backend=<librustc_codegen_gcc>`, making this file the bridge between the build-system CLI and rustc invocation. `config.example.toml` documents the expected TOML keys.

## Risks
The parser rejects unknown TOML keys and missing values, which is good for correctness but makes config extensions breaking unless updated here. Download support only handles Linux x86_64 prebuilt `libgccjit.so`; other platforms must provide `gcc-path`. The `split_args`-based handling preserves quotes rather than shell-unquoting, so environment-provided flags must match the build system's expectations. Cross-compilation assumes `<target-triple>-gcc` exists.

## Test/Build Signals
Successful setup is visible through printed `Using ... as path for libgccjit`, populated `RUSTFLAGS`, and commands that can find `librustc_codegen_gcc.<so|dylib>`. Failure signals include config parse errors, unsupported OS errors, missing `rust-src`/rustc metadata, failed downloads, and missing `libgccjit.version`.
