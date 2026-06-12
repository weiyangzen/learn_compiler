# Research: sources/rustup/ci/actions-templates/linux-builds-template.yaml

## Purpose

This template defines Linux, Android, Solaris/illumos/NetBSD-like, and other Unix target build matrices for PR, main/release, and stable/scheduled workflows.

## Important APIs and Data Structures

Important structures are generated jobs `build-linux-pr`, `build-linux-main`, `build-linux-stable`, a `mode` matrix (`dev`, `release`), a broad target matrix, ARM runner inclusion, `TARGET`/`SKIP_TESTS` env setup, Docker image selection, `ci/fetch-rust-docker.bash`, `ci/run.bash`, artifact uploads, AWS deploy steps, and cache cleanup.

## Control Flow

Generated jobs select targets based on skip markers. Runtime flow checks out sources, installs rustup and stable toolchain, installs the target, fetches/builds a Docker image, runs the build inside Docker, uploads release artifacts, and deploys release trees on protected branch pushes.

## Dependencies

It depends on GitHub Actions, Docker, rust-lang/rust Docker images, rustup target components, AWS CLI/secrets/OIDC, Cargo caches, and repository scripts for Docker fetching, build, and deploy preparation.

## Integration Points

The template integrates with release artifact production for many non-Windows targets and with S3 buckets for dev-static and rustup-builds deployments.

## Risks

Risks include Docker image drift, BuildKit workaround fragility, target availability changes, cross-compilation linker/package failures, and deploy conditions/secrets misconfiguration.

## Test and Build Signals

Signals include generated `ci.yaml` content, GitHub Actions job results, and the `check` job running `./ci/actions-templates/gen-workflows.sh` followed by `git diff --exit-code`.
