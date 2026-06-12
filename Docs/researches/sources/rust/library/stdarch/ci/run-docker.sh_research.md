# Research: sources/rust/library/stdarch/ci/run-docker.sh

## Purpose
This script runs the normal stdarch test/build script inside target-specific Docker images.

## Important APIs/Data Structures
- Required argument: `<TARGET>` unless using the fallback loop.
- Derived `HOST_LINKER` cargo environment variable for host build scripts.
- Docker image tag: `stdarch`.
- Forwarded environment: `TARGET`, `STDARCH_TEST_EVERYTHING`, `STDARCH_DISABLE_ASSERT_INSTR`, `NOSTD`, `NORUN`, `RUSTFLAGS`, `CARGO_UNSTABLE_BUILD_STD`, and `PROFILE`.

## Control Flow
If no argument is passed, the script's outer guard exits with usage, so the later fallback loop is effectively unreachable. With a target, it generates the lockfile, builds `ci/docker/<target>/Dockerfile`, creates writable output directories, and runs `ci/run.sh <target>` inside the container with read-only checkout and writable artifact mounts.

## Dependencies
It depends on POSIX `sh`, Docker, cargo, rustc, target-specific Dockerfiles, the Rust sysroot, and `ci/run.sh`.

## Integration Points
The `test` job in `main.yml` uses this script for Linux targets that are not thumb bare-metal targets. It gives cross-target tests a consistent containerized environment.

## Risks
The no-argument loop is dead because of the earlier usage exit; if maintainers expect all-target behavior, that is misleading. As with intrinsic Docker tests, writable mount setup must be correct because the checkout is read-only. Missing Dockerfiles or broken target toolchains fail before Rust tests run.

## Test/Build Signals
Success means the target Docker image built and `ci/run.sh` passed inside it. The script itself mostly validates container orchestration; Rust build/test signal comes from the inner script.
