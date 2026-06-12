# Research: sources/rust/src/ci/docker/host-x86_64/x86_64-gnu-miri/check-miri.sh

## Purpose

This CI script runs the Miri test suite in the x86_64 GNU Miri job, with behavior adjusted for PR versus non-PR CI and host target quirks.

## Important APIs and Data Structures

Its interface is a sequence of `x.py`/tool commands controlled by environment variables such as `PR_CI_JOB` and `HOST_TARGET`. It also selects target-specific cases via a shell `case` statement.

## Control Flow

The script runs with strict shell settings, detects PR CI to choose a smaller or larger workload, handles host-specific target logic, runs Miri checks/tests, and skips or includes commands depending on platform support.

## Dependencies

It depends on `x.py`, a built Rust toolchain, Miri source/tooling, CI environment variables, and host target naming.

## Integration Points

The `x86_64-gnu-miri` Docker job uses it to validate Miri before merge and in broader CI.

## Risks

Miri tests are sensitive to toolchain stage, target support, and PR time budgets. Host-target conditionals can become stale as support changes. Skipping too much in PR CI can hide regressions.

## Test and Build Signals

Signals are green Miri CI jobs, expected reduced workload under `PR_CI_JOB`, and no unsupported-target failures.
