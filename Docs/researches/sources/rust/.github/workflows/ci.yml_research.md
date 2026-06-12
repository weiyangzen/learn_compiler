# Research: sources/rust/.github/workflows/ci.yml

## Purpose
Primary GitHub Actions workflow for Rust CI, covering PR, try, auto, try-perf, merge queue, and workflow-dispatch runs.

## Important APIs/Data Structures
Defines `calculate_matrix`, matrix `job`, and `outcome` jobs; uses `actions/checkout`, artifact upload, Rust CI scripts, citool, AWS/S3/sccache environment, CodeBuild support, and matrix JSON from `src/ci/github-actions`.

## Control Flow
The workflow classifies run type, computes the CI matrix, executes each matrix job with setup/install/verification/build/artifact/metrics steps, and publishes toolstate for auto builds.

## Dependencies
Depends heavily on repository CI scripts under `src/ci`, GitHub secrets, AWS credentials, Docker, submodules, rustup/cargo, and bors branch conventions.

## Integration Points
This is the central orchestration layer between GitHub Actions, Rust bootstrap CI, artifact storage, metrics, and toolstate publishing.

## Risks
Matrix or environment mistakes can skip critical builders, expose deploy paths incorrectly, break forks, or fail artifact uploads; many steps are platform and branch sensitive.

## Test/Build Signals
Successful workflow runs produce passing matrix jobs, uploaded artifacts where expected, postprocessed metrics, and toolstate publication on auto builds.
