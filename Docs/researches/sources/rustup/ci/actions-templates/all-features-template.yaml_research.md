# Research: sources/rustup/ci/actions-templates/all-features-template.yaml

## Purpose

This Actions template defines an additional PR/merge-group job that checks rustup across all feature combinations on Linux and Windows.

## Important APIs and Data Structures

Important structures are the `build-all-features` job, OS/target matrix, Windows OpenSSL and NASM setup, Cargo cache, `cargo-all-features` installation, target installation, and `RUSTFLAGS: -D warnings`.

## Control Flow

When generated into CI, the job runs only for pull requests and merge groups, installs stable Rust, prepares target-specific tooling, installs `cargo-check-all-features`, and runs `cargo check-all-features --root-only`.

## Dependencies

It depends on GitHub Actions runners, rustup stable, OpenSSL on Windows, NASM for `aws-lc-rs`, `Swatinem/rust-cache`, and the external cargo-all-features Git repository.

## Integration Points

The template integrates with `gen-workflows.sh`, `Cargo.toml` feature metadata, and the generated `build-all-features` CI job.

## Risks

Risks include external tool install failures, feature-combination explosion, Windows OpenSSL path drift, and false confidence because it does not self-test install scripts or Docker images.

## Test and Build Signals

Signals include generated `ci.yaml` content, GitHub Actions job results, and the `check` job running `./ci/actions-templates/gen-workflows.sh` followed by `git diff --exit-code`.
