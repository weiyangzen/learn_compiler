# Research: sources/ninja/.github/dependabot.yml

## Purpose

`dependabot.yml` configures Dependabot for the Ninja repository. Its only configured ecosystem is GitHub Actions, so it asks Dependabot to check workflow action versions weekly.

## Important APIs and Data Structures

- `version: 2` selects the modern Dependabot config schema.
- `updates` contains one entry.
- `package-ecosystem: "github-actions"` targets workflow dependencies.
- `directory: "/"` scans workflows from the repository root.
- `schedule.interval: "weekly"` controls update cadence.

## Control Flow

There is no runtime control flow. GitHub's Dependabot service reads the YAML, scans action references, and opens update PRs on its schedule.

## Dependencies

The file depends on GitHub Dependabot support and the repository's GitHub Actions workflow files.

## Integration Points

It integrates with `.github/workflows/*.yml` by keeping third-party action versions current. It also indirectly affects CI security and maintenance churn.

## Risks

Only GitHub Actions are covered; Python, CMake, system packages, and other dependencies are not monitored here. Weekly updates can change CI behavior if upstream actions introduce breaking changes.

## Test and Build Signals

Signals are service-level rather than local build signals: Dependabot should recognize the config, open valid workflow update PRs, and leave normal CI green after generated action bumps.
