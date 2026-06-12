# Research: sources/rust-bindgen/ci/test.sh

## Purpose
This is bindgen's main CI test driver. It configures LLVM/libclang paths, builds without warnings, runs bindgen tests, checks generated-output cleanliness, runs integration tests, and optionally performs a Rust-for-Linux build smoke test.

## Important APIs/data structures
Functions are `set_llvm_env`, `assert_no_diff`, and `get_cargo_args`. Environment knobs include `LLVM_PATH`, `BINDGEN_RELEASE_BUILD`, `BINDGEN_NO_DEFAULT_FEATURES`, `BINDGEN_FEATURE_RUNTIME`, `BINDGEN_FEATURE_EXTRA_ASSERTS`, and `BINDGEN_RUST_FOR_LINUX_TEST`.

## Control flow
The script enables strict Bash mode, exports LLVM-related paths, derives cargo flags, runs `RUSTFLAGS="-Dwarnings" cargo check`, runs tests in `bindgen-tests`, asserts no diff, runs `bindgen-integration`, and conditionally downloads/builds selected Linux Rust targets.

## Dependencies
It requires Cargo, Rust, LLVM/Clang, git, and for the optional Linux path, sudo apt, rustup, make, and Linux kernel sources.

## Integration points
It integrates bindgen crate builds, bindgen test crates, integration tests, generated-file cleanliness, and the external Rust-for-Linux consumer workflow.

## Risks
Environment variables must be set consistently. `assert_no_diff` mutates the index with `git add -u` before checking diffs. The Linux test pins `LINUX_VERSION` and depends on network and system packages.

## Test/build signals
Passing signals are warning-free `cargo check`, passing test suites, a clean git diff, and optional successful kernel object builds.
