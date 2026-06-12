# Research: sources/rust/src/ci/citool/tests/jobs.rs

## Purpose

This integration test file runs the compiled citool CLI against a fixture jobs YAML and snapshots matrix output for auto, try, custom try, PR, and main workflows.

## Important APIs and Data Structures

Tests are `auto_jobs`, `try_jobs`, `try_custom_jobs`, `pr_jobs`, and `main_jobs`. Helper `get_matrix` invokes `cargo run -q calculate-job-matrix --jobs-file <fixture>` with controlled GitHub environment variables and captures stdout.

## Control Flow

Each test chooses an event name, commit message, and branch ref, runs the CLI in a clean environment with only required GitHub variables and `PATH`, then compares stdout to inline `insta` snapshots containing `jobs=...` JSON and `run_type=...`.

## Dependencies

It depends on Cargo, the citool binary, `insta`, the fixture `tests/test-jobs.yml`, and environment variables `GITHUB_EVENT_NAME`, `COMMIT_MESSAGE`, `GITHUB_REF`, `GITHUB_RUN_ID`, and `GITHUB_RUN_ATTEMPT`.

## Integration Points

These tests verify the CLI boundary, not just internal functions, so they protect the exact text consumed by GitHub Actions workflow steps.

## Risks

Snapshots are intentionally brittle: any output ordering or formatting change requires review. Running `cargo run` inside tests is slower than unit tests and depends on PATH/cargo availability.

## Test and Build Signals

Signals are passing insta snapshots and successful CLI execution for every supported run type.
