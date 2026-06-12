# Research: sources/rust/src/tools/cargotest/main.rs

## Purpose

`main.rs` is a real-world Cargo regression harness. It clones pinned revisions of external Rust projects and runs `cargo test` with selected packages, features, manifests, and test filters.

## Important APIs and Data Structures

`Test` describes each external repository with repo URL, short name, commit SHA, optional lockfile, package filters, feature set, optional manifest path, and libtest filters. `TEST_REPOS`, `test_repo`, `clone_repo`, and `run_cargo_test` drive the harness.

## Control Flow

`main` reads the Cargo executable path and output directory, then runs all or filtered tests in reverse `TEST_REPOS` order. Each test initializes or reuses a git repository, fetches the pinned commit with progressively deeper depth values, resets and cleans it, optionally writes a lockfile, and executes `cargo test`.

## Dependencies

The program uses only standard library process, path, environment, and filesystem APIs. Runtime dependencies are network access, `git`, the supplied Cargo executable, and each external repository's build dependencies.

## Integration Points

This tool integrates with Rust/Cargo validation by testing projects such as iron, ripgrep, tokei, xsv, servo selectors, and diesel. Environment variables disable Cargo cross tests, cap lints to warnings, and adjust Windows MSVC linkers for CI.

## Risks

External repositories can disappear, force-pushed commits may be unavailable, dependencies may break over time, and network flakiness can make results noisy. Some repositories are intentionally filtered to avoid random or excessive tests.

## Test and Build Signals

Signals are successful `git fetch/reset/clean` for every pinned SHA, successful `cargo test` status for selected repositories, and reproducible results when rerun against the same output cache.
