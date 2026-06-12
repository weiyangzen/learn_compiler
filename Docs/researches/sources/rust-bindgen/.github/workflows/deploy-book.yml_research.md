# Research: sources/rust-bindgen/.github/workflows/deploy-book.yml

## Purpose
Defines the documentation deployment workflow for the bindgen book.

## Important APIs/Data Structures
Important workflow data includes the `on` triggers (pushes to main), jobs `push`, `deploy-book`, and reused actions `actions/checkout@v4`, `JamesIves/github-pages-deploy-action@3.7.1`.

## Control Flow
GitHub Actions executes the workflow as: checkout without persisted credentials, build and test the mdBook content, then deploy generated book output to gh-pages.

## Dependencies
Depends on mdBook archive download, mdbook build/test, and JamesIves GitHub Pages deploy action. It also depends on GitHub-hosted runners, repository secrets where referenced, and checkout state from the triggering event.

## Integration Points
Integrates repository automation with the Rust workspace manifests and CI/release scripts in this subset.

## Risks
Workflow syntax, action versions, external download URLs, matrix size, secrets, and event-condition expressions are all failure points. Release workflows are especially sensitive to tag/version consistency and permission scopes.

## Test/Build Signals
The build signal is successful completion of the listed jobs on the configured trigger. For PR-facing workflows, required status checks should map to the terminal success or release job semantics.
