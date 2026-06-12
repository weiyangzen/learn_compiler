# Research: sources/rust/library/stdarch/ci/intrinsic-test-docker.sh

## Purpose
This script runs intrinsic tests for one target inside that target's Docker image.

## Important APIs/Data Structures
- Required argument: `<TARGET>`.
- Derived variable: `HOST_LINKER` sets the cargo linker environment variable for the host tuple.
- Docker image tag: `stdarch`.
- Mounted directories: cargo home, Rust sysroot, read-only checkout, writable `target`, `c_programs`, and `rust_programs`.
- Forwarded environment includes `TARGET`, `PROFILE`, `STDARCH_DISABLE_ASSERT_INSTR`, `NOSTD`, `NORUN`, `RUSTFLAGS`, `CARGO_UNSTABLE_BUILD_STD`, and `TEST_SAMPLE_INTRINSICS_PERCENTAGE`.

## Control Flow
The script exits with usage if no target is supplied. For a valid target, it generates a lockfile, builds `ci/docker/<target>/Dockerfile`, prepares output directories, then runs `ci/intrinsic-test.sh` inside the container with the host Rust sysroot mounted read-only and the checkout mounted read-only.

## Dependencies
It depends on POSIX `sh`, Docker, rustc, cargo, a target-specific Dockerfile, and the companion `ci/intrinsic-test.sh` script. It also expects writable host `target`, `c_programs`, and `rust_programs` directories.

## Integration Points
The `intrinsic-test` job in `main.yml` invokes this script for AArch64, big-endian AArch64, ARMv7, and x86_64 targets. It isolates cross-compilation and emulator/toolchain dependencies from the GitHub runner.

## Risks
Dockerfile absence or drift breaks target execution. Read-only checkout mounting means generated or temporary build artifacts must go to the mounted writable directories. Host linker override is necessary for build scripts; wrong tuple transformation can break cross builds.

## Test/Build Signals
Success means the container built and `ci/intrinsic-test.sh` completed for the requested target. Failures can indicate Docker setup, toolchain, C intrinsic comparison, or Rust program test issues.
