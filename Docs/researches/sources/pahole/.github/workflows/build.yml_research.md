# Research: sources/pahole/.github/workflows/build.yml

## Purpose
This GitHub Actions workflow runs pahole's Debian build matrix on pull requests, pushes, and a daily scheduled trigger.

## Important APIs/data structures
The workflow name is `dwarves-build`. It defines one `debian` job on `ubuntu-latest` with matrix entries `default`, `gcc-12`, and `clang`, mapping to script targets `RUN`, `RUN_GCC12`, and `RUN_CLANG`. Concurrency groups are keyed by `ci-build-${{ github.head_ref }}`.

## Control flow
The job checks out the repository, then runs `./.github/scripts/build-debian.sh SETUP ${{ matrix.target }}`. Because the script receives explicit phases, it performs setup and one matrix run; cleanup is not passed in this workflow.

## Dependencies
It depends on GitHub-hosted Ubuntu runners, `actions/checkout@v4`, Docker availability on the runner, and the repository's Debian build script.

## Integration points
This workflow is the top-level CI entry for containerized build validation. It delegates build details to `build-debian.sh`.

## Risks
The workflow does not pass a `CLEANUP` phase, so Docker container cleanup relies on runner disposal or external cleanup rather than the script's cleanup branch. The concurrency key uses `github.head_ref`, which may be empty for push events and group unrelated pushes together. Scheduled builds run the same matrix without branch-specific naming in the concurrency key.

## Test/build signals
A green matrix means Debian setup, compiler installation, CMake configure, build, and install succeeded for default, GCC 12, and Clang configurations.
