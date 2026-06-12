# Research: sources/rust/src/ci/docker/host-x86_64/dist-various-2/build-x86_64-fortanix-unknown-sgx-toolchain.sh

## Purpose

This script builds or installs the x86_64 Fortanix SGX target toolchain prerequisites in the `dist-various-2` CI image.

## Important APIs and Data Structures

Its shell functions include prerequisite installation via sourced `shared.sh`; the important output is SGX-capable tooling and libraries for `x86_64-fortanix-unknown-sgx`.

## Control Flow

The script runs with strict shell settings, sources shared Docker helpers, installs prerequisites, downloads/builds required SGX toolchain components, and places them into locations used by later Rust target builds.

## Dependencies

It depends on bash, Docker `shared.sh`, package managers/download tools provided by the base image, and Fortanix SGX toolchain source/archive availability.

## Integration Points

The corresponding Dockerfile invokes it so Rust CI can build/distribute the Fortanix SGX target.

## Risks

SGX tooling is niche and version-sensitive; upstream archive changes or missing system packages can break image construction. Sourced helper behavior is part of the contract.

## Test and Build Signals

Signals are successful Docker image build and downstream `x86_64-fortanix-unknown-sgx` dist/test steps finding the expected linker/runtime pieces.
