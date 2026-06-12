# Research: sources/rust/src/ci/docker/host-x86_64/dist-x86_64-linux/dist.sh

## Purpose

This CI job script runs the primary x86_64 Linux distribution build inside its Docker image.

## Important APIs and Data Structures

Its important interface is the sequence of `python3 ../x.py` bootstrap commands. It builds `opt-dist` with `rust.debug=true` and conditionally runs additional dist/validation work depending on `DIST_TRY_BUILD`.

## Control Flow

The script runs with `set -eux`, invokes bootstrap to build optimized distribution artifacts, and skips slower/full distribution steps for try builds when `DIST_TRY_BUILD` is set.

## Dependencies

It depends on Python 3, `x.py`, the configured Docker image toolchain, bootstrap config defaults, and environment variables such as `DIST_TRY_BUILD`.

## Integration Points

GitHub Actions and Docker image definitions use this script for the `dist-x86_64-linux` job. Its artifacts feed release/dist validation and try-build downloads.

## Risks

Changing command order or flags can alter released artifacts or try-build performance. `DIST_TRY_BUILD` must stay aligned with citool's default try-job injection.

## Test and Build Signals

Signals are successful `opt-dist`/dist execution, produced tarballs/installers, and faster try builds that still create the intended downloadable artifacts.
