# Research: sources/rust/src/tools/rustfmt/.github/workflows/mac.yml

## Purpose

Defines rustfmt macOS build and test CI.

## Important APIs and Data Structures

The workflow runs on push to `main` and pull requests. It has a macOS job matrix over target `x86_64-apple-darwin` and release channels `nightly` and `stable`.

## Control Flow

The job checks out sources, installs rustup without a default toolchain, adds the macOS target, and runs `./ci/build_and_test.sh` with `CFG_RELEASE_CHANNEL` set.

## Dependencies

Depends on GitHub Actions macOS runners, rustup installation, and rustfmt's shared Unix CI script.

## Integration Points

Integrated with cross-platform rustfmt validation to catch Darwin-specific build/test issues.

## Risks

Risks include macOS runner image changes, target availability, and network/rustup failures.

## Test and Build Signals

Signals are passing build/test steps for both stable and nightly release-channel matrix entries.
