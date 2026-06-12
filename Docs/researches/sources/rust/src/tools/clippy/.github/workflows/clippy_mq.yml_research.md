# Research: sources/rust/src/tools/clippy/.github/workflows/clippy_mq.yml

## Purpose

This merge-queue workflow runs Clippy's broad validation set across multiple hosts, metadata generation, and integration projects. It is the heavier CI gate for queued merges.

## Important APIs and Data Structures

Jobs include `base`, `metadata_collection`, `integration_build`, `integration`, and `conclusion`. The host matrix covers Linux x86_64, Linux i686, Windows x86_64 MSVC, and macOS aarch64. The integration matrix runs the built integration test binary against selected public crates.

## Control Flow

The base job installs toolchains and dependencies, builds tests with `internal`, runs core crate tests, and executes `.github/driver.sh`. Metadata collection runs `cargo collect-metadata`. Integration build compiles the integration test, uploads stripped binaries, and integration jobs download and run them for each configured project.

## Dependencies

It depends on GitHub Actions, rustup, Cargo, OS package installation for i686 Linux, upload/download artifact actions, `jq`, and the Clippy repository's integration test infrastructure.

## Integration Points

The workflow mirrors PR testing but expands host coverage and integration coverage for the merge queue. It integrates with the conclusion job pattern so skipped or failed dependencies block merging.

## Risks

Integration tests depend on external repositories and can be slow or flaky. Host-specific setup and artifact executable bits are sensitive to runner changes. `NO_FMT_TEST=1` skips formatting here, so formatting coverage must come from other workflows.

## Test and Build Signals

Signals include all matrix host tests passing, metadata collection succeeding, integration binary artifact produced and downloaded, all integration crate runs succeeding, and a successful conclusion job.
