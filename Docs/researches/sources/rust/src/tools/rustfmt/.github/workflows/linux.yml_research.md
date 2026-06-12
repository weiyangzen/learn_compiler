# Research: sources/rust/src/tools/rustfmt/.github/workflows/linux.yml

## Purpose

Defines rustfmt Linux build and test CI.

## Important APIs and Data Structures

The workflow runs on push to `main` and pull requests. It has a `test` job on Ubuntu with a matrix over target `x86_64-unknown-linux-gnu` and release channels `nightly` and `stable`, with `CFG_RELEASE_CHANNEL` exported.

## Control Flow

The job checks out sources, installs rustup with no default toolchain, adds the matrix target, then runs `./ci/build_and_test.sh`.

## Dependencies

Depends on GitHub Actions Ubuntu runners, rustup network installation, Cargo/Rust toolchains selected by CI scripts, and rustfmt's `ci/build_and_test.sh`.

## Integration Points

Integrated as the primary Linux validation workflow for rustfmt across stable and nightly channels.

## Risks

Risks include rustup/network failures, CI script assumptions about channel names, and low parallelism increasing queue time.

## Test and Build Signals

Signals are successful target installation and a passing `Build and Test` step for both release channels.
