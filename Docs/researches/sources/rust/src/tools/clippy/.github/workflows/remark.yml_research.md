# Research: sources/rust/src/tools/clippy/.github/workflows/remark.yml

## Purpose

This workflow validates Clippy markdown and book documentation. It runs remark linting, link checking, and `mdbook build`.

## Important APIs and Data Structures

The workflow runs on `merge_group` and `pull_request`, sets `MDBOOK_VERSION`, installs Node.js 24, installs remark packages, downloads mdBook, runs `remark -u lint -f .`, invokes Rust's linkchecker script, and builds `book`.

## Control Flow

The job checks out code, installs Node and remark tooling, downloads mdBook into a local directory added to `GITHUB_PATH`, installs nightly with rust-docs for link checking, fetches `linkcheck.sh`, runs the checker for the Clippy book, and builds the book. A conclusion job validates the result.

## Dependencies

It depends on GitHub Actions, npm packages, mdBook release tarballs, rustup nightly, Rust documentation, curl, the rust-lang/rust linkchecker script, and `jq`.

## Integration Points

The workflow guards Clippy's book and markdown quality. It complements code tests by catching broken documentation links and markdown lint violations before merge.

## Risks

The workflow downloads external tools at runtime, so network or upstream release failures can break CI. Linkchecker behavior can change with the rust-lang/rust master script. Markdown lint rules are determined by the installed npm package versions.

## Test and Build Signals

Signals include successful remark linting, linkcheck completion without broken links, successful mdBook build, and a passing conclusion job.
