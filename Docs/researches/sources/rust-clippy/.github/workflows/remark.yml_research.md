# Research: sources/rust-clippy/.github/workflows/remark.yml

## Purpose
Checks Clippy markdown documentation style, book links, and mdBook build.

## Important APIs/data structures
Sets `MDBOOK_VERSION=0.5.1`. Installs Node 24, remark packages, mdBook binary, nightly rust-docs, Rust linkchecker script, and runs remark, linkcheck, and `mdbook build book`.

## Control flow
On PR and merge-group events, it checks out code, installs documentation tools, lints markdown, verifies links against the book using Rust's linkchecker, builds the book, then runs a conclusion job.

## Dependencies
Depends on npm packages, mdBook release archive, rustup nightly with rust-docs, external linkchecker script from rust-lang/rust, and GitHub Actions.

## Integration points
Protects Clippy book and markdown quality independently of Rust code tests.

## Risks
Network downloads from npm, GitHub releases, and raw GitHub can fail independently of code changes. Tool version bumps can introduce new lint failures.

## Test/build signals
Successful remark lint, linkchecker run, mdBook build, and conclusion job are the expected signals.
