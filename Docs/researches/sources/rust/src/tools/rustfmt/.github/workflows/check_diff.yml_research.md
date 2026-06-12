# Research: sources/rust/src/tools/rustfmt/.github/workflows/check_diff.yml

## Purpose

Defines a manually triggered GitHub Actions workflow for comparing a rustfmt fork/branch against latest rustfmt formatting behavior.

## Important APIs and Data Structures

The workflow exposes dispatch inputs for clone URL, branch name, language edition, style edition, optional commit hash, and optional rustfmt config list. It has one `diff_check` job on Ubuntu.

## Control Flow

Actions checks out the repository, builds the `check_diff` binary in `./check_diff`, assembles optional CLI flags from inputs, then runs `target/release/check_diff` with clone/branch and edition/style-edition options.

## Dependencies

Depends on GitHub Actions, `actions/checkout@v4`, Cargo, the `check_diff` crate, Bash, and user-provided repository inputs.

## Integration Points

Integrated as a maintainer tool for evaluating rustfmt behavior changes before or during review.

## Risks

Risks include command-line injection or quoting issues from workflow inputs, stale assumptions about `check_diff` arguments, and untrusted fork URLs being fetched in CI.

## Test and Build Signals

Signals are successful build of `check_diff` and a completed diff run with `CHECK_DIFF_LOG=info`.
