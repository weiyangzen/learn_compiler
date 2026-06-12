# Research: sources/rust/src/ci/citool/tests/test-jobs.yml

## Purpose

This fixture YAML models a reduced Rust CI job database for citool integration tests.

## Important APIs and Data Structures

Important sections are `runners`, shared `envs`, and job lists `pr`, `try`, `auto`, and `optional`. It uses YAML anchors and merge keys for runner defaults, production envs, platform-specific jobs, Docker image overrides, and optional try-only jobs.

## Control Flow

Tests load this file through citool's `--jobs-file`. The job loader expands merge keys, applies run-type base environments, auto-registers PR jobs into auto jobs, injects try defaults when appropriate, and serializes selected jobs into snapshots.

## Dependencies

It depends on the schema in `jobs.rs`, YAML merge key behavior, and integration tests in `tests/jobs.rs`.

## Integration Points

The fixture is the controlled input for matrix-output snapshots, covering Linux, macOS, Windows, auto, PR, try, custom try, optional, environment merging, doc URLs, free disk, and `IMAGE` overrides.

## Risks

If it drifts too far from production `jobs.yml`, tests may miss real policy failures. If it is too production-like, snapshots become noisy. Required schema additions must be reflected here.

## Test and Build Signals

Signals are stable integration-test snapshots and fixture coverage of the matrix behaviors citool promises.
