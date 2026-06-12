# Research: sources/rust/src/ci/docker/host-x86_64/dist-various-1/install-aarch64-none-elf.sh

## Purpose

This Docker image helper installs the aarch64-none-elf toolchain or prerequisite into a Rust CI container.

## Important APIs and Data Structures

The file is a shell script rather than an API module. Its important interface is the installed aarch64-none-elf GCC commands/files made available to later Docker build stages. It downloads Arm's GCC 9.2 aarch64-none-elf archive and extracts it under `/usr/local`.

## Control Flow

The script runs with shell tracing/error handling, downloads or installs the required archive/packages, extracts or configures them into the container filesystem, and leaves binaries on PATH or in conventional toolchain locations for subsequent CI scripts.

## Dependencies

It depends on `curl`, `tar`, xz support, and the Arm developer download URL.

## Integration Points

It is included by the Dockerfile for the corresponding host-x86_64 CI image. Later bootstrap, dist, or test steps depend on the installed aarch64-none-elf support being present and executable.

## Risks

Pinned URLs, archive layouts, and package names can go stale. Network failures or upstream changes break image builds.

## Test and Build Signals

Signals are successful Docker image build, the expected aarch64-none-elf GCC executables or sysroot files present in the image, and downstream Rust target builds/tests reaching the installed toolchain without path or linker errors.
