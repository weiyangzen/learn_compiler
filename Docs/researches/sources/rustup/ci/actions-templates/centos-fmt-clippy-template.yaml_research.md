# Research: sources/rustup/ci/actions-templates/centos-fmt-clippy-template.yaml

## Purpose

This template defines the central `check` CI job for workflow generation, CentOS bootstrap smoke testing, shell linting, TOML/Rust formatting, cargo check, and clippy.

## Important APIs and Data Structures

Important steps include full checkout with tags, `gen-workflows.sh` validation, cargo registry/build caches, installing rustup with rustfmt/clippy, running `ci/raw_init.sh` inside `centos:7`, shellcheck over shell scripts, Taplo formatting, `cargo fmt --all --check`, `cargo check --all --all-targets --features test`, and clippy with `-D warnings`.

## Control Flow

The job bootstraps tooling, validates generated workflow consistency, runs legacy-platform initialization inside Docker, then performs formatting and Rust static checks.

## Dependencies

It depends on GitHub Actions, Docker, CentOS 7 image, shellcheck, Taplo, Cargo, rustfmt, clippy, and the repository's installer script.

## Integration Points

The template integrates with generated `ci.yaml`, the shell/bootstrap scripts, `.taplo.toml`, `Cargo.toml`, and Rust source linting.

## Risks

Risks include Docker/CentOS availability, shellcheck coverage changing as file globs change, generated workflow drift, and cache invalidation problems hiding stale build outputs.

## Test and Build Signals

Signals include generated `ci.yaml` content, GitHub Actions job results, and the `check` job running `./ci/actions-templates/gen-workflows.sh` followed by `git diff --exit-code`.
