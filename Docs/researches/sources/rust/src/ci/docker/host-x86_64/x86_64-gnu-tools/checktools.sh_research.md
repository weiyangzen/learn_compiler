# Research: sources/rust/src/ci/docker/host-x86_64/x86_64-gnu-tools/checktools.sh

## Purpose

This CI script builds and tests Rust developer tools such as rustdoc, check-tools, Clippy, rustfmt, and selected UI lint behavior.

## Important APIs and Data Structures

The main interface is its `python3 $X_PY build/test ...` command sequence. It temporarily disables `set -e` around one no-fail-fast test invocation to collect failures, then restores strict error handling.

## Control Flow

It builds stage 2 compiler/rustdoc, runs tool tests with selected skips/no-fail-fast behavior, then runs `check-tools`, Clippy, rustfmt, and a focused UI lint test that checks unused-result behavior.

## Dependencies

It depends on shell env `X_PY`, Python 3, bootstrap, tool sources under `src/tools`, compiletest, and a configured x86_64 GNU Docker image.

## Integration Points

The `x86_64-gnu-tools` CI job uses this script to keep bundled developer tools and related lints healthy.

## Risks

Tool tests can be long and flaky; command ordering affects whether later tools run after earlier failures. Focused UI tests are coupled to test paths and expected lint output.

## Test and Build Signals

Signals are successful stage 2 build, green check-tools/Clippy/rustfmt tests, and the focused UI lint command producing expected results.
