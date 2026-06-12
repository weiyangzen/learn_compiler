# Research: sources/rust/src/tools/rustfmt/.github/workflows/integration.yml

## Purpose

Defines rustfmt integration tests against a matrix of external Rust projects.

## Important APIs and Data Structures

The workflow triggers on pushes to `main` and pull requests. The `integration-tests` job runs on Ubuntu with a matrix of project names and several allowed-failure entries using `allow-failure` metadata.

## Control Flow

Each job checks out rustfmt, installs rustup with no default toolchain, then runs `./ci/integration.sh` with `INTEGRATION` and `TARGET` environment variables. Allowed-failure matrix entries use `continue-on-error`.

## Dependencies

Depends on GitHub Actions, rustup installation from `sh.rustup.rs`, external integration test scripts, network access, and target `x86_64-unknown-linux-gnu`.

## Integration Points

Integrated with rustfmt CI to detect formatting regressions across real-world crates while limiting organization-wide parallelism.

## Risks

Risks include flaky external projects, allowed failures masking real regressions, network/rustup failures, and matrix concurrency limits slowing feedback.

## Test and Build Signals

Signals are per-integration job statuses; non-allowed failures block CI, while allowed failures provide advisory results.
