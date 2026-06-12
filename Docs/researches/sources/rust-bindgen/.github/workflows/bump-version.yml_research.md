# Research: sources/rust-bindgen/.github/workflows/bump-version.yml

## Purpose
Defines the manual release-preparation workflow that bumps crate versions and opens a changelog PR.

## Important APIs/Data Structures
Important workflow data includes the `on` triggers (workflow_dispatch with minor or patch level), jobs `workflow_dispatch`, `bump-version`, and reused actions `actions/checkout@v4`, `chainguard-dev/actions/setup-gitsign@main`, `taiki-e/install-action@v1`, `actions/setup-node@v4`, `peter-evans/create-pull-request@v5`.

## Control Flow
GitHub Actions executes the workflow as: checkout, gitsign setup, cargo-release, sd, npm/doctoc, version bump, changelog insertion, and create-pull-request.

## Dependencies
Depends on cargo release, cargo pkgid, sd, doctoc, gitsign, and GitHub pull-request permissions. It also depends on GitHub-hosted runners, repository secrets where referenced, and checkout state from the triggering event.

## Integration Points
Integrates repository automation with the Rust workspace manifests and CI/release scripts in this subset.

## Risks
Workflow syntax, action versions, external download URLs, matrix size, secrets, and event-condition expressions are all failure points. Release workflows are especially sensitive to tag/version consistency and permission scopes.

## Test/Build Signals
The build signal is successful completion of the listed jobs on the configured trigger. For PR-facing workflows, required status checks should map to the terminal success or release job semantics.
