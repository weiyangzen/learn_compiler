# Research: sources/rust/compiler/rustc_codegen_gcc/.github/workflows/release.yml

## Purpose
This workflow runs CI with the backend and sysroot compiled in release mode, including LTO-oriented checks.

## Important APIs/Data Structures
It sets `RUST_BACKTRACE` and `LLVM_BIN_DIR`, runs a matrix over successful-rustc test shards, and has a `success_release` summary job.

## Control Flow
The build job installs dependencies, downloads and installs GCC 15 libgccjit, writes config, sets default `cc` to gcc-14, prepares libcore, builds release backend and release sysroot, runs cargo tests, cleans, prepares full dependencies, extends failing UI tests, runs rustc tests with embedded bitcode, then performs Rust and cross-language LTO assembly checks.

## Dependencies
It depends on Ubuntu packages, rustup, Cargo, `./y.sh`, GCC artifacts, `objdump`, GCC/ar for C LTO objects, and repository test projects.

## Integration Points
It validates release-mode sysroot behavior, rustc successful test shards, cargo wrapper release builds, linker-plugin LTO, and cross-language LTO expectations.

## Risks
Assembly grep checks are brittle across toolchain/codegen output changes. The workflow comments note LTO cannot be enabled for some stdarch tests due to proc-macro issues. Release sysroot builds are slower and more sensitive to dependency cache misses.

## Test/Build Signals
The core signals are successful `./y.sh build --sysroot --release --release-sysroot`, rustc shard tests, absence of non-inlined calls in LTO objdump output, and summary job success.
