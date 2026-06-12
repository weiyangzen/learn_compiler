# Research: sources/rustup/.github/renovate.json

## Purpose

This Renovate configuration controls automated dependency update PRs for rustup, including Cargo, GitHub Actions, grouping, and lockfile maintenance behavior.

## Important APIs and Data Structures

Important keys include `$schema`, `extends`, `labels`, `lockFileMaintenance`, `prCreation`, `rangeStrategy`, `minimumReleaseAge`, `github-actions.managerFilePatterns`, and `packageRules` for Cargo patch/minor suppression plus grouped `opentelemetry` and `windows-rs` updates.

## Control Flow

Renovate reads the config, scans manifests and CI YAML files, waits at least three days for releases, updates lockfiles rather than widening ranges, opens immediate PRs, and schedules lockfile maintenance before 4am Monday.

## Dependencies

It depends on Renovate's schema, `config:recommended`, `customManagers:githubActionsVersions`, Cargo manager support, and GitHub Actions manager support for files under `ci/`.

## Integration Points

The file integrates with dependency-management workflow, CI templates, Cargo.lock updates, and labels for dependency PR triage.

## Risks

Risks include disabled Cargo patch/minor updates hiding important fixes, manager patterns missing `.github/workflows`, and grouped updates increasing PR blast radius.

## Test and Build Signals

Signals are Renovate config validation, dependency PRs labeled `dependencies`, grouped update PRs, and scheduled lockfile-maintenance branches.
