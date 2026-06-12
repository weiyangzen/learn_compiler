# Research: sources/rust/src/ci/citool/Cargo.toml

## Purpose

This manifest defines the `citool` binary crate used to calculate Rust CI job matrices, run jobs locally, upload metrics, and generate CI reports/dashboards.

## Important APIs and Data Structures

It declares package name `citool`, version `0.1.0`, edition `2024`, and dependencies such as `anyhow`, `askama`, `build_helper` with metrics support, `clap`, `diff`, `glob-match`, `insta`, `serde`, `serde_json`, `serde_yaml`, and `ureq`.

## Control Flow

Cargo uses the manifest to build `src/main.rs` as a CLI binary and compile test modules. Dependency selection enables YAML job parsing, JSON metrics parsing, HTTP downloads, template rendering, CLI parsing, snapshot tests, and diff reporting.

## Dependencies

It depends on the surrounding Rust workspace, the `build_helper` crate, and locked crate versions in `Cargo.lock`.

## Integration Points

GitHub Actions generation, local Docker job execution, post-merge reports, Datadog upload, and test dashboards all compile through this manifest.

## Risks

Dependency or edition changes can break CI tooling before the compiler build starts. Askama templates and clap command definitions must remain compatible with dependency versions. Enabling extra dependencies here affects CI tool build time.

## Test and Build Signals

Signals are `cargo check --manifest-path src/ci/citool/Cargo.toml`, successful `cargo test` for citool, and lockfile consistency.
