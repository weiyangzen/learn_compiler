# Research: sources/rust/library/stdarch/ci/intrinsic-test.sh

## Purpose
This script runs stdarch intrinsic comparison tests for a configured target, then runs generated Rust test programs for that target.

## Important APIs/Data Structures
- Required environment: `TARGET`.
- Environment/configuration: `RUSTFLAGS`, `PROFILE`, `CC=clang`, target-specific `CFLAGS`, and `TEST_SKIP_INTRINSICS`.
- Cargo manifest alias: `INTRINSIC_TEST=--manifest-path=crates/intrinsic-test/Cargo.toml`.
- Input data: `intrinsics_data/x86-intel.xml` for x86_64 and `intrinsics_data/arm_intrinsics.json` for ARM/AArch64.

## Control Flow
The script sets warning-deny and LLVM verification flags, defaults `PROFILE` to `release`, selects include paths and skip lists by target, then runs the intrinsic-test binary. x86_64 unsets its cargo runner around the intrinsic-test command, then restores normal behavior for later testing. Finally it runs `cargo test --manifest-path=rust_programs/Cargo.toml --target "$TARGET" --profile "$PROFILE"`.

## Dependencies
It depends on `clang`, target sysroot include directories, target-specific skip-list files, cargo, `crates/intrinsic-test`, intrinsic metadata files, and `rust_programs/Cargo.toml`.

## Integration Points
This is the inner script called by `ci/intrinsic-test-docker.sh` and therefore by the workflow's `intrinsic-test` job. It bridges external C intrinsic definitions and Rust intrinsic implementations.

## Risks
The big-endian AArch64 `CFLAGS` line contains `{AARCH64_BE_TOOLCHAIN}` without a `$`, which looks suspicious and may rely on shell literal behavior or be a bug. Include path drift can break C compilation. Skip-list accuracy matters: too broad hides missing support, too narrow breaks CI.

## Test/Build Signals
Passing this script validates that generated intrinsic tests compile/run against metadata and that generated Rust programs pass for the target/profile. The `-D warnings` and `-Z verify-llvm-ir` flags add strict compiler and LLVM IR validation.
