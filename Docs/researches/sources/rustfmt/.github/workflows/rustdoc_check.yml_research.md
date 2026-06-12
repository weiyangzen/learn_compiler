# Research: sources/rustfmt/.github/workflows/rustdoc_check.yml

## Purpose

This GitHub Actions workflow runs the rustfmt `rustdoc check` automation.

## Important APIs and Data Structures

Important data includes the workflow `name`, trigger `push to `main` and pull requests`, job matrix or inputs, pinned `actions/checkout` usage, and shell/Cargo commands in the job steps.

## Control Flow

Actions starts the workflow from its trigger, checks out the repository, installs or uses tooling as declared, then runs `cargo doc` with private items, layout output, link-to-definition, unstable options, and warnings denied.

## Dependencies

It depends on Ubuntu runners, rustup, nightly-capable rustdoc options, Cargo, and the `rustfmt-nightly` and `rustfmt-config_proc_macro` packages.

## Integration Points

It integrates with rustfmt CI and release automation rather than compiler codegen. The workflow files define the public automation contract for maintainers and contributors.

## Risks

Risks include stale pinned actions, runner image changes, matrix condition mistakes, toolchain installation failures, and commands that drift from local developer workflows.

## Test and Build Signals

The signal is rustdoc finishing with `-Dwarnings` and no dependency docs built.
