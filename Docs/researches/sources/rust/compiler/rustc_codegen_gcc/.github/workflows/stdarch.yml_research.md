# Research: sources/rust/compiler/rustc_codegen_gcc/.github/workflows/stdarch.yml

## Purpose
This workflow validates stdarch tests against a release-mode sysroot, with and without Intel SDE runner support.

## Important APIs/Data Structures
It uses a matrix over `cargo_runner` values: an Intel SDE command and an empty native runner. It writes `download-gccjit = true` to config.

## Control Flow
The job installs packages and newer binutils, optionally installs Intel SDE, prepares libcore, builds release backend/sysroot, conditionally cleans for native runs, prepares dependencies, runs mini/std/libcore/cargo tests for native runs, and runs stdarch tests either natively or through SDE with skip lists.

## Dependencies
It depends on Ubuntu packages, plucky binutils, Intel SDE downloads for one matrix entry, `./y.sh`, downloaded libgccjit through config, and the sysroot stdarch Cargo manifest.

## Integration Points
It ties backend sysroot builds to Rust's stdarch crate tests and uses `CARGO_TARGET_X86_64_UNKNOWN_LINUX_GNU_RUNNER` for emulated CPU feature testing.

## Risks
External Intel SDE URLs and binutils repository availability can break CI. Skip lists encode current unsupported or problematic tests. The SDE path skips the broader mini/std/libcore preflight that native runs execute.

## Test/Build Signals
Signals are successful release sysroot build, native mini/std/libcore/cargo tests, and stdarch cargo test completion with configured environment and skip lists.
