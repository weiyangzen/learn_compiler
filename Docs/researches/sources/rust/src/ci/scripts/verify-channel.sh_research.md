# Research: sources/rust/src/ci/scripts/verify-channel.sh

## Purpose
This script ensures PRs that change a release channel target the matching branch.

## Important APIs/Data Structures
It reads `src/ci/channel`, maps `nightly` to `main`, `beta` to `beta`, and `stable` to `stable`, and compares against `ciBaseBranch`.

## Control Flow
It skips try-perf and automation branches, reads the channel, determines the required branch, then errors if the PR base branch does not match.

## Dependencies
It depends on shared CI helpers, GitHub Actions branch environment, and a valid `src/ci/channel` value.

## Integration Points
Release-management workflows use this guard to keep beta/stable changes on their corresponding branches.

## Risks
Unknown channel values fail. The skip logic assumes specific automation branch names.

## Test/Build Signals
Signals are a skip message on automation builds, or success/failure based on channel-to-branch match.
