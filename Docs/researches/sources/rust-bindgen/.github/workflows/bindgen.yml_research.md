# Research: sources/rust-bindgen/.github/workflows/bindgen.yml

## Purpose
Defines the primary GitHub Actions CI workflow for rust-bindgen.

## Important APIs/Data Structures
Important workflow data includes the `on` triggers (push, pull_request, and merge_group events on main), jobs `push`, `pull_request`, `merge_group`, `rustfmt`, `clippy`, `msrv`, `minimal`, `docs`, `quickchecking`, `test-expectations`, `test`, `test-book`, and 2 more, and reused actions `actions/checkout@v4`, `dtolnay/rust-toolchain@master`, `KyleMayes/install-llvm-action@v2.0.5`.

## Control Flow
GitHub Actions executes the workflow as: rustfmt, clippy, MSRV, minimal feature, docs, quickchecking build, expectation tests, matrix integration tests, book tests, help/version checks, and a final success gate.

## Dependencies
Depends on cargo fmt, cargo clippy, cargo test, cargo check, cargo doc, ci/test.sh, mdbook, install-llvm-action, and jq. It also depends on GitHub-hosted runners, repository secrets where referenced, and checkout state from the triggering event.

## Integration Points
Integrates repository automation with the Rust workspace manifests and CI/release scripts in this subset.

## Risks
Workflow syntax, action versions, external download URLs, matrix size, secrets, and event-condition expressions are all failure points. Release workflows are especially sensitive to tag/version consistency and permission scopes.

## Test/Build Signals
The build signal is successful completion of the listed jobs on the configured trigger. For PR-facing workflows, required status checks should map to the terminal success or release job semantics.
