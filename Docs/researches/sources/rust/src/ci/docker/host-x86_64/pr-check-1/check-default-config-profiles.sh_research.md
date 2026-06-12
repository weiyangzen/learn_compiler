# Research: sources/rust/src/ci/docker/host-x86_64/pr-check-1/check-default-config-profiles.sh

## Purpose

This PR-check script validates that default bootstrap config profile TOML files remain usable.

## Important APIs and Data Structures

Its interface is a loop over config profile files in the repository's config directory, invoking bootstrap/config validation for each profile.

## Control Flow

The script runs with strict bash settings, discovers `*.toml` profile files, and checks each one so PRs cannot merge a broken default configuration profile.

## Dependencies

It depends on bash, repository config profile paths, and the bootstrap command used for config validation.

## Integration Points

The `pr-check-1` CI job uses this as part of fast validation for configuration templates.

## Risks

If profile discovery is too broad it can validate non-profile files; if too narrow it misses broken defaults. Changes to bootstrap config validation commands must update this script.

## Test and Build Signals

Signals are a green PR-check job and every default profile passing bootstrap config validation.
