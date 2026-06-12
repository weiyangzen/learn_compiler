# Research: sources/rustfmt/.github/workflows/windows.yml

## Purpose

This GitHub Actions workflow runs the rustfmt `windows` automation.

## Important APIs and Data Structures

Important data includes the workflow `name`, trigger `push to `main` and pull requests`, job matrix or inputs, pinned `actions/checkout` usage, and shell/Cargo commands in the job steps.

## Control Flow

Actions starts the workflow from its trigger, checks out the repository, installs or uses tooling as declared, then runs `cargo run --manifest-path ci/Cargo.toml build-and-test` over i686/x86_64 GNU/MSVC targets and nightly/stable channels.

## Dependencies

It depends on Windows runners, rustup-init.exe, target components, optional MSYS2 paths for GNU targets, Cargo, and CI helper code.

## Integration Points

It integrates with rustfmt CI and release automation rather than compiler codegen. The workflow files define the public automation contract for maintainers and contributors.

## Risks

Risks include stale pinned actions, runner image changes, matrix condition mistakes, toolchain installation failures, and commands that drift from local developer workflows.

## Test and Build Signals

The signal is successful build-and-test across the Windows target/channel matrix.
