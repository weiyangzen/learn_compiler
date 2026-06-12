# Research: sources/meson/.github/workflows/nonnative.yml

## Purpose
Defines the Meson GitHub Actions workflow for cross-only compilation tests. It narrows execution with branch/path filters, assigns permissions, and uses concurrency settings where appropriate.

## Important APIs/Data Structures
Important structures are workflow triggers under `on`, optional `concurrency`, `permissions`, and `jobs`. Jobs in this file include: push, pull_request, cross-only-armhf, cross-cuda. Notable reusable actions include: actions/checkout@v4, actions/checkout@v4.

## Control Flow
GitHub evaluates trigger filters, creates the job matrix if present, checks out the repository, installs platform/toolchain dependencies, then runs Meson's test/build command(s). Representative command entries include: - run: |, run: bash -c 'source /ci/env_vars.sh; cd $GITHUB_WORKSPACE; ./run_tests.py $CI_ARGS --cross ubuntu-armhf.json --cross-only', run: bash -c 'source /ci/env_vars.sh; cd $GITHUB_WORKSPACE; ./run_tests.py $CI_ARGS --cross cuda-cross.json --cross-only'.

## Dependencies
Depends on GitHub Actions runners, the listed setup/cache/upload actions, platform package managers, Python, and Meson repository scripts such as `run_tests.py`, `run_project_tests.py`, `run_unittests.py`, `meson.py`, or CI image helpers as referenced by the workflow.

## Integration Points
Integrates repository changes with CI coverage for the platform or task named by the workflow. Environment variables such as `MESON_CI_JOBNAME`, compiler selections, backend choices, and cache keys are consumed by Meson's test infrastructure and artifact collection.

## Risks
Risks include runner image drift, package-manager changes, cache key staleness, path filters missing relevant files, secrets-gated publishing steps silently skipping in forks, and matrix-specific environment differences hiding failures outside the covered combinations.

## Test/Build Signals
Passing signal is a green GitHub Actions run for ubuntu-armhf and cuda-cross containers running run_tests.py --cross-only. Failure artifacts, uploaded logs, or job-specific command output provide the primary debugging signal.
