# Research: sources/rust/src/ci/docker/run.sh

## Purpose

This is the main wrapper for running Rust CI Docker images locally or in CI. It selects the host-specific image directory, builds or pulls images, mounts the checkout/output/cache paths, configures environment variables, and invokes Docker with the right script/command.

## Important APIs and Data Structures

Important variables include `image`, `dev`, `script_dir`, `docker_dir`, `ci_dir`, `root_dir`, `objdir`, `args`, `env`, `volumes`, and Docker command options assembled through the script. It sources `src/ci/shared.sh` and supports options for development mode, image selection, read-only source mounts, sccache, toolstate, Docker script override, and GCC codegen setup.

## Control Flow

The script parses CLI flags, determines host machine, validates Dockerfile/image availability, prepares cargo/tmp/core/toolstate directories, configures cache and AWS env passthrough, decides whether the source mount is read-only, handles nested Docker detection, optionally builds the Docker image, chooses the CI command from env/defaults, runs `docker ...`, and performs cleanup/permission fixes afterward.

## Dependencies

It depends on Docker, bash, CI shared shell helpers, repository layout under `src/ci/docker/host-*`, environment variables from GitHub Actions/citool, cargo cache directories, and host OS behavior.

## Integration Points

Citool local runs, CI jobs, and developers invoke this script to reproduce Docker-based builders. Host image scripts and Dockerfiles rely on the environment and mounts it establishes.

## Risks

Mount and permission mistakes can corrupt the checkout or produce root-owned files. Environment passthrough controls secrets and caches, so changes need care. Nested Docker and read-only source modes are subtle. Output format and exit status are consumed by CI.

## Test and Build Signals

Signals are successful local `src/ci/docker/run.sh <image>` runs, expected Docker image build/use, correct object directory artifacts, no unwanted source writes when read-only, and proper nonzero exit on job failure.
