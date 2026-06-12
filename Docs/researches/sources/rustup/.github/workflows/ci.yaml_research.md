# Research: sources/rustup/.github/workflows/ci.yaml

## Purpose

This generated GitHub Actions workflow is rustup's main CI pipeline for pull requests, merge queues, pushes, scheduled runs, manual dispatch, cross-platform builds, formatting/lint checks, documentation publishing, release artifacts, and final status aggregation.

## Important APIs and Data Structures

Important structures are workflow triggers, 14 jobs (`build-windows-*`, `build-linux-*`, `build-macos-*`, `build-freebsd-*`, `check`, `build-all-features`, `doc`, `conclusion`), target matrices, `TARGET` and `SKIP_TESTS` environment propagation, cache keys based on `Cargo.lock` and rustc commit hash, artifact uploads, AWS deploy steps, and final `needs` aggregation.

## Control Flow

Events select branch-specific jobs. Platform jobs checkout with tags, install rustup/toolchains/targets, build in native hosts or Docker/VMs, optionally run tests, upload release artifacts, and deploy release trees on protected branch pushes. The `check` job regenerates CI from templates, runs shell/TOML/Rust formatting, `cargo check`, and clippy. The `conclusion` job validates all needed jobs succeeded or were skipped.

## Dependencies

It depends on GitHub Actions, rustup-init installers, Cargo, rustfmt, clippy, Docker, FreeBSD VM action, macOS runners, Windows toolchains, NASM, MinGW, AWS credentials/OIDC, mdbook, cache/upload-artifact actions, and scripts under `ci/`.

## Integration Points

The workflow integrates generated templates in `ci/actions-templates`, release preparation scripts, S3 buckets (`dev-static-rust-lang-org`, `rustup-builds`), documentation deployment to `gh-pages`, and branch policy through the conclusion job.

## Risks

Risks include generated-file drift, duplicated keys introduced by template expansion, fragile cache keys, platform runner availability, secrets/OIDC misconfiguration, deploy conditions firing on the wrong branch, and broad matrix cost.

## Test and Build Signals

Signals are GitHub Actions job results, `./ci/actions-templates/gen-workflows.sh && git diff --exit-code`, uploaded `rustup-init-*` artifacts, formatting/clippy success, and the final `conclusion` job.
