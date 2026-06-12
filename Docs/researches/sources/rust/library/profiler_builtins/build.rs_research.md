# Research: sources/rust/library/profiler_builtins/build.rs

## Purpose
This build script locates or compiles the profiler portion of LLVM `compiler-rt` for Rust's profiling runtime.

## Important APIs/Data Structures
The script uses `cc::Build`, a fixed `profile_sources` list of compiler-rt C/C++ files, and helper functions `tracked_env_var` and `tracked_env_var_or_fallback` to emit Cargo rerun directives for environment variables.

## Control Flow
`main` first checks `LLVM_PROFILER_RT_LIB`; if set to an archive path, it emits link search and static link directives and exits. Otherwise it reads Cargo target cfg variables, configures compiler flags/defines for MSVC versus non-MSVC targets, adds Unix locking and atomic capability defines, locates the LLVM compiler-rt root from `RUST_COMPILER_RT_FOR_PROFILER` or a fallback path, registers source/include directories as rerun inputs, adds all profiler sources, disables warnings, and compiles `profiler-rt`.

## Dependencies
The script depends on `std::env`, `std::path::PathBuf`, Cargo build-script conventions, and the `cc` crate. It also assumes a compiler-rt source tree containing `lib/profile` and `include`.

## Integration Points
Bootstrap can inject either `LLVM_PROFILER_RT_LIB` or `RUST_COMPILER_RT_FOR_PROFILER`. Cargo consumes emitted `cargo::rustc-link-*`, `cargo::rerun-if-*`, and warning lines.

## Risks
Missing or moved compiler-rt sources trigger an assertion. Target-specific defines are ABI-sensitive, especially MSVC aliases and Unix/Windows platform source selection. The fallback relative path only works in the expected repository layout.

## Test/Build Signals
The main signal is successful build-script execution and native compilation. Rerun directives provide incremental correctness for environment and source changes; link failures usually indicate archive path, compiler-rt layout, or target flag issues.
