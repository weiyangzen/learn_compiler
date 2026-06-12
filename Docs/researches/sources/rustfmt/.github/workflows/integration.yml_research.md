# Research: sources/rustfmt/.github/workflows/integration.yml

## Purpose

This GitHub Actions workflow runs the rustfmt `integration` automation.

## Important APIs and Data Structures

Important data includes the workflow `name`, trigger `push to `main` and pull requests`, job matrix or inputs, pinned `actions/checkout` usage, and shell/Cargo commands in the job steps.

## Control Flow

Actions starts the workflow from its trigger, checks out the repository, installs or uses tooling as declared, then runs the `ci` crate's `integration` command over a throttled matrix of downstream projects with some allowed failures.

## Dependencies

It depends on GitHub Actions, rustup installation, Cargo, `ci/Cargo.toml`, downstream integration definitions, and `TARGET=x86_64-unknown-linux-gnu`.

## Integration Points

It integrates with rustfmt CI and release automation rather than compiler codegen. The workflow files define the public automation contract for maintainers and contributors.

## Risks

Risks include stale pinned actions, runner image changes, matrix condition mistakes, toolchain installation failures, and commands that drift from local developer workflows.

## Test and Build Signals

The signal is matrix completion, with required integrations passing and configured allowed-failure legs not blocking the workflow.
