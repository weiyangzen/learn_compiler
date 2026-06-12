# Research: sources/rustfmt/.github/workflows/check_diff.yml

## Purpose

This GitHub Actions workflow runs the rustfmt `Diff Check` automation.

## Important APIs and Data Structures

Important data includes the workflow `name`, trigger `manual `workflow_dispatch` with clone, branch, edition, style edition, optional commit, and config inputs`, job matrix or inputs, pinned `actions/checkout` usage, and shell/Cargo commands in the job steps.

## Control Flow

Actions starts the workflow from its trigger, checks out the repository, installs or uses tooling as declared, then runs the `check_diff` release binary against a selected fork/branch with the requested edition options.

## Dependencies

It depends on GitHub Actions, Ubuntu runners, Cargo, the `check_diff` crate, and user-supplied fork metadata.

## Integration Points

It integrates with rustfmt CI and release automation rather than compiler codegen. The workflow files define the public automation contract for maintainers and contributors.

## Risks

Risks include stale pinned actions, runner image changes, matrix condition mistakes, toolchain installation failures, and commands that drift from local developer workflows.

## Test and Build Signals

The signal is a completed `diff_check` job that reports formatting diffs or exits cleanly.
