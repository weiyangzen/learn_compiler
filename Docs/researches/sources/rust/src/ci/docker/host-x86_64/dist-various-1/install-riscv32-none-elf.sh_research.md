# Research: sources/rust/src/ci/docker/host-x86_64/dist-various-1/install-riscv32-none-elf.sh

## Purpose

This Docker image helper installs the riscv32-none-elf toolchain or prerequisite into a Rust CI container.

## Important APIs and Data Structures

The file is a shell script rather than an API module. Its important interface is the installed riscv32-unknown-elf GCC commands/files made available to later Docker build stages. It downloads a mirrored nightly RISC-V 32-bit ELF GCC archive and extracts it into `/usr/local`.

## Control Flow

The script runs with shell tracing/error handling, downloads or installs the required archive/packages, extracts or configures them into the container filesystem, and leaves binaries on PATH or in conventional toolchain locations for subsequent CI scripts.

## Dependencies

It depends on `curl`, `tar`, gzip, and `ci-mirrors.rust-lang.org`.

## Integration Points

It is included by the Dockerfile for the corresponding host-x86_64 CI image. Later bootstrap, dist, or test steps depend on the installed riscv32-none-elf support being present and executable.

## Risks

Pinned URLs, archive layouts, and package names can go stale. Network failures or upstream changes break image builds.

## Test and Build Signals

Signals are successful Docker image build, the expected riscv32-unknown-elf GCC executables or sysroot files present in the image, and downstream Rust target builds/tests reaching the installed toolchain without path or linker errors.
