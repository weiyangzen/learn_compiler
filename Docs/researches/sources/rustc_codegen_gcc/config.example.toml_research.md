# Research: sources/rustc_codegen_gcc/config.example.toml

## Purpose
This example configuration documents how the build system should locate libgccjit. It defaults to downloading a prebuilt libgccjit artifact and shows a commented local `gcc-path` alternative.

## Important APIs/Data Structures
The file exposes two keys consumed by `ConfigFile` in `build_system/src/config.rs`: `gcc-path`, a string path to a GCC/libgccjit build directory, and `download-gccjit`, a boolean toggle.

## Control Flow
When copied to `config.toml`, `download-gccjit = true` causes `ConfigInfo::setup_gcc_path` to derive the expected libgccjit commit from `libgccjit.version` and download the shared library when absent. Uncommenting `gcc-path` and setting `download-gccjit = false` makes setup use a local libgccjit directory instead.

## Dependencies
It depends on the parser in `config.rs`; unknown or incorrectly typed keys are rejected. Download mode depends on Linux x86_64 prebuilt releases and network access.

## Integration Points
The file is the starting point for local developer setup. The `info`, `build`, `test`, `cargo`, and `rustc` commands all eventually consume equivalent config values.

## Risks
Leaving both `gcc-path` and `download-gccjit = true` configured causes the code to ignore `gcc-path` with a warning. Download mode is not portable to every platform, so non-Linux-x86_64 users need a real `gcc-path`.

## Test/Build Signals
The relevant signal is `ConfigInfo` successfully printing or using a libgccjit path. Parse failures indicate invalid TOML, unknown keys, or no usable source for libgccjit.
