# Research: sources/rust/library/compiler-builtins/ci/run-docker.sh

## Purpose
This script builds and runs per-target Docker images for compiler-builtins CI testing.

## Important APIs/Data Structures
Important variables are `host_arch`, `emulated`, `build_cmd`, `build_args`, `run_args`, and `run_cmd`. The `run()` function handles one target directory from `ci/docker/`.

## Control Flow
The script prepares `target` and lockfiles, decides whether the target is emulated, configures Docker BuildKit cache on GitHub Actions, shares host Rust/Cargo on Linux when possible, or uses container Rust otherwise. It builds `builtins-<target>` and runs `ci/run.sh <target>` inside the container with relevant environment variables.

## Dependencies
It depends on Bash, Docker/buildx, Cargo, rustc, target-specific Dockerfiles under `ci/docker`, optional compiler-rt sources, and environment flags like `DOCKER_BASE_IMAGE`, `MAY_SKIP_LIBM_CI`, and `RUST_COMPILER_RT_ROOT`.

## Integration Points
It is the outer wrapper for `ci/run.sh`, enabling cross-target CI and qemu/emulated scenarios. It also preserves target build cache through mounts or a Docker volume.

## Risks
The assignment `run_cmd="$run_cmd HOME=/tmp" "USING_CONTAINER_RUSTC=1"` is unusual Bash syntax and must be handled carefully if edited. Docker-created files can become root-owned unless precreated, which the script mitigates. Read-only checkout mounts mean generated outputs must go to mounted target/cache paths.

## Test/Build Signals
Successful runs mean the image built and `ci/run.sh` completed. Failures usually identify a Docker build problem, target setup issue, or downstream test failure.
