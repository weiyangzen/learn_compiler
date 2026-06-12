# Research: sources/rust-bindgen/.github/workflows/publish.yml

## Purpose
Defines the crates.io publish workflow chained after a successful Release workflow.

## Important APIs/Data Structures
Important workflow data includes the `on` triggers (workflow_run completion for Release), jobs `workflow_run`, `cargo-publish`, and reused actions `actions/checkout@v4`, `dtolnay/rust-toolchain@master`.

## Control Flow
GitHub Actions executes the workflow as: checkout, stable toolchain install, cargo publish for bindgen, and cargo publish for bindgen-cli.

## Dependencies
Depends on CARGO_REGISTRY_TOKEN secret, cargo publish, and workflow_run metadata. It also depends on GitHub-hosted runners, repository secrets where referenced, and checkout state from the triggering event.

## Integration Points
Integrates repository automation with the Rust workspace manifests and CI/release scripts in this subset.

## Risks
Workflow syntax, action versions, external download URLs, matrix size, secrets, and event-condition expressions are all failure points. Release workflows are especially sensitive to tag/version consistency and permission scopes.

## Test/Build Signals
The build signal is successful completion of the listed jobs on the configured trigger. For PR-facing workflows, required status checks should map to the terminal success or release job semantics.
