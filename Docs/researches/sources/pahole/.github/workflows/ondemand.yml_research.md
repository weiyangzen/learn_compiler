# Research: sources/pahole/.github/workflows/ondemand.yml

## Purpose
This workflow provides a manual `workflow_dispatch` entry point for running the reusable vmtest workflow with caller-selected kernel, architecture, LLVM version, pahole revision, and runner.

## Important APIs/data structures
Inputs are `arch`, `llvm-version`, `kernel`, `pahole`, and `runs-on`, with defaults `x86_64`, `18`, `LATEST`, `master`, and `ubuntu-24.04`. The single job is `vmtest`, which uses `./.github/workflows/vmtest.yml`.

## Control flow
When manually triggered, GitHub collects input values and passes them through `with` to the reusable vmtest workflow. The displayed job name includes the selected kernel, LLVM version, and pahole revision.

## Dependencies
It depends on GitHub Actions reusable workflows and the local `vmtest.yml`. Actual build dependencies are delegated to that workflow and its scripts.

## Integration points
This is an operator-facing entry point for ad hoc validation outside the default PR/push matrix. It allows testing different kernels or pahole revisions without editing workflow files.

## Risks
Inputs are strings and are passed into downstream actions/scripts; downstream workflow must validate that values are meaningful. Expensive runner choices or kernel builds can consume substantial CI time. The default pahole input differs from `test.yml` matrix entries that pass `none`.

## Test/build signals
Success means the reusable vmtest completed for the manually selected parameter set, including pahole build, kernel build, selftests, and function comparison.
