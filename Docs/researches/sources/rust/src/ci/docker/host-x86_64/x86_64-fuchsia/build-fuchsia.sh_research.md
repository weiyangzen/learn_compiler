# Research: sources/rust/src/ci/docker/host-x86_64/x86_64-fuchsia/build-fuchsia.sh

## Purpose

This script prepares and builds Rust support for the x86_64 Fuchsia CI job.

## Important APIs and Data Structures

Important variables include checkout/control flags such as `KEEP_CHECKOUT`; the output is a Fuchsia checkout/toolchain state sufficient for Rust build/test integration.

## Control Flow

It runs with strict bash/pipefail settings, sets up paths, optionally cleans or keeps an existing checkout, fetches/synchronizes Fuchsia dependencies, and runs the build steps required by the CI image.

## Dependencies

It depends on bash, network access to Fuchsia repositories/tools, the base Docker image packages, and expected checkout paths.

## Integration Points

The `x86_64-fuchsia` Docker image/job invokes this before Rust bootstrap tests the Fuchsia target.

## Risks

Fuchsia infrastructure changes frequently; pinned paths or bootstrap commands can go stale. Large checkouts make cleanup and `KEEP_CHECKOUT` behavior important for reproducibility and disk usage.

## Test and Build Signals

Signals are successful Fuchsia setup/build in Docker and downstream Rust Fuchsia target commands finding the generated SDK/toolchain pieces.
