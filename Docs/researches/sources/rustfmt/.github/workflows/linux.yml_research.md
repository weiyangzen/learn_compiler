# Research: sources/rustfmt/.github/workflows/linux.yml

## Purpose

This GitHub Actions workflow runs the rustfmt `linux` automation.

## Important APIs and Data Structures

Important data includes the workflow `name`, trigger `push to `main` and pull requests`, job matrix or inputs, pinned `actions/checkout` usage, and shell/Cargo commands in the job steps.

## Control Flow

Actions starts the workflow from its trigger, checks out the repository, installs or uses tooling as declared, then runs `cargo run --manifest-path ci/Cargo.toml build-and-test` for Linux nightly and stable release channels.

## Dependencies

It depends on Ubuntu runners, rustup, the x86_64 Linux target, Cargo, CI helper code, and `RUSTFLAGS=-D warnings`.

## Integration Points

It integrates with rustfmt CI and release automation rather than compiler codegen. The workflow files define the public automation contract for maintainers and contributors.

## Risks

Risks include stale pinned actions, runner image changes, matrix condition mistakes, toolchain installation failures, and commands that drift from local developer workflows.

## Test and Build Signals

The signal is successful build-and-test for both nightly and stable Linux matrix entries.
