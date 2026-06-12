# Research: sources/rust/src/bootstrap/src/core/sanity.rs

## Purpose
This file performs bootstrap environment sanity checks and tool discovery before build steps run. It validates required commands, selected interpreters, target support, C/C++ tool availability, musl setup, wasm compiler requirements, and selected downloaded-LLVM prerequisites.

## Important APIs/Data Structures
- `Finder` caches `PATH` searches for command names and exposes `maybe_have` and `must_have`.
- `STAGE0_MISSING_TARGETS` lists targets temporarily absent from stage0 rustc's built-in target list.
- `LIBSTDCXX_MIN_VERSION_THRESHOLD` is the minimum GNU libstdc++ version expected when using prebuilt CI LLVM.
- `check(build: &mut Build)` is the main sanity entry point.

## Control Flow
`check` computes whether to skip target sanity based on `BOOTSTRAP_SKIP_TARGET_SANITY`, command kind, and selected paths such as `mir-opt` or `miri`. It validates Windows `PATH`, requires git for managed repositories, checks libstdc++ compatibility for CI LLVM, determines whether CMake is needed, and discovers Python, Node.js, Yarn, GDB, and reuse.

It then queries `initial_rustc --print target-list`, decides whether tool checks can be skipped for dry-run or non-build commands, and iterates targets. For each target it skips special cases, validates target existence against rustc, the missing-target allowlist, explicit target files, or `RUST_TARGET_PATH`, then checks C compiler and archiver tools when required. It checks host C++ compilers and external FileCheck, ensures target configs exist, validates wasm compiler-builtins requirements, no-std constraints, musl roots, MSVC CMake generator support, and `wasm-component-ld` availability.

## Dependencies
The file depends on `Build`, `Subcommand`, `Kind`, `Target`, `CompilerBuiltins`, command execution helpers, environment/filesystem APIs, and, outside tests, `Builder` plus the `tool` build step for libc++ version detection.

## Integration Points
Final config values from `core/config` drive all decisions here. `target_selection.rs` predicates are used through target methods. `download.rs` output and downloaded LLVM settings affect CMake and libstdc++ checks. Build steps rely on `sanity::check` to fail early for missing tools and invalid target configuration.

## Risks
Tool discovery is environment-sensitive and can fail differently across platforms. Skipping target sanity for some commands avoids false positives but can hide invalid config until later. The custom target search walks `RUST_TARGET_PATH`, which may be expensive or surprising. The CMake Visual Studio generator check is Windows-specific and depends on command output text.

## Test/Build Signals
The listed tests indirectly exercise target and config parsing, but this file is mostly validated by running bootstrap commands on real hosts. Strong signals include early, clear failures for missing `git`, `cmake`, compilers, musl libc, FileCheck, and wasm linker tools, plus successful startup for `check`, `fmt`, `setup`, and dry-run paths where tool checks are intentionally skipped.
