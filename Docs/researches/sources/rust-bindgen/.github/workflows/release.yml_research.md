# Research: sources/rust-bindgen/.github/workflows/release.yml

## Purpose
Defines the cargo-dist generated release workflow for tagged builds and GitHub release artifacts.

## Important APIs/Data Structures
Important workflow data includes the `on` triggers (pull_request and semver-like tag pushes), jobs `pull_request`, `push`, `plan`, `build-local-artifacts`, `build-global-artifacts`, `host`, `announce`, and reused actions `actions/checkout@v4`, `actions/upload-artifact@v4`, `actions/download-artifact@v4`.

## Control Flow
GitHub Actions executes the workflow as: dist planning, platform artifact builds, global artifact builds, and release hosting/upload coordination.

## Dependencies
Depends on cargo-dist, jq, artifact upload/download actions, GitHub token permissions, and target matrices emitted by dist. It also depends on GitHub-hosted runners, repository secrets where referenced, and checkout state from the triggering event.

## Integration Points
Integrates repository automation with the Rust workspace manifests and CI/release scripts in this subset.

## Risks
Workflow syntax, action versions, external download URLs, matrix size, secrets, and event-condition expressions are all failure points. Release workflows are especially sensitive to tag/version consistency and permission scopes.

## Test/Build Signals
The build signal is successful completion of the listed jobs on the configured trigger. For PR-facing workflows, required status checks should map to the terminal success or release job semantics.
