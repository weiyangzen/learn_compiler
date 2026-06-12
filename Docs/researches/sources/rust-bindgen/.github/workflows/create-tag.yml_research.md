# Research: sources/rust-bindgen/.github/workflows/create-tag.yml

## Purpose
Defines the release tag creation workflow for merged automated version bumps or manual commit input.

## Important APIs/Data Structures
Important workflow data includes the `on` triggers (closed pull_request events and workflow_dispatch commit input), jobs `pull_request`, `workflow_dispatch`, `create-tag`, and reused actions `actions/checkout@v4`, `dtolnay/rust-toolchain@stable`, `mathieudutour/github-tag-action@v6.2`.

## Control Flow
GitHub Actions executes the workflow as: select commit, install Rust, extract bindgen version, and create the tag.

## Dependencies
Depends on git rev-parse, cargo pkgid, dtolnay toolchain, and github-tag-action. It also depends on GitHub-hosted runners, repository secrets where referenced, and checkout state from the triggering event.

## Integration Points
Integrates repository automation with the Rust workspace manifests and CI/release scripts in this subset.

## Risks
Workflow syntax, action versions, external download URLs, matrix size, secrets, and event-condition expressions are all failure points. Release workflows are especially sensitive to tag/version consistency and permission scopes.

## Test/Build Signals
The build signal is successful completion of the listed jobs on the configured trigger. For PR-facing workflows, required status checks should map to the terminal success or release job semantics.
