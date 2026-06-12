# Research: sources/rust/compiler/rustc_codegen_gcc/.github/workflows/ci.yml

## Purpose
This workflow is the primary `rustc_codegen_gcc` CI pipeline for pushes to `master` and pull requests.

## Important APIs/Data Structures
It defines global `RUST_BACKTRACE` and `LLVM_BIN_DIR`, a matrix over libgccjit packages and test command groups, plus separate `duplicates`, `spell_check`, `build_system`, and summary `success` jobs.

## Control Flow
The build job checks out code, installs the Rust toolchain, caches Cargo artifacts, installs packages, downloads libgccjit artifacts, writes `config.toml`, builds and tests the backend/sysroot, cleans, prepares dependencies, adjusts failing lists for no-int128 GCC, and runs matrix tests. Summary success validates dependency job results with `jq`.

## Dependencies
It depends on Ubuntu 24.04, rustup, Cargo, `./y.sh`, `gcc-15.deb` artifacts, apt packages, rust-cache, typos, cspell, and repository test scripts.

## Integration Points
This file integrates the build system, formatting, clippy, spell checking, duplicate intrinsic checking, cargo tests, sysroot builds, and rustc test slices into GitHub Actions.

## Risks
Downloaded release artifacts and apt package availability can destabilize CI. The summary job currently needs `build`, `duplicates`, and `build_system` but not `spell_check`, so spell checking may not gate merge queue success through that summary. Matrix command strings are shell-expanded and must remain compatible with `y.sh test`.

## Test/Build Signals
Signals include successful build matrix completion, `./y.sh fmt --check`, clippy with default and no-default features, build-system cargo tests, duplicate checks, and final `jq` summary validation.
