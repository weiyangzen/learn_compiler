# Research: sources/rust/src/ci/scripts/setup-environment.sh

## Purpose
This script derives and exports CI environment variables from job metadata and platform defaults.

## Important APIs/Data Structures
It parses `EXTRA_VARIABLES` as JSON via `jq`, writes variables through `ciCommandSetEnv`, detects `dist-*` and `*-alt` job names, and sets `IMAGE` for Linux builders when absent.

## Control Flow
The script validates and iterates extra variables, exports each locally and to GitHub Actions, marks dist builders as `DEPLOY` or `DEPLOY_ALT`, then sets Linux jobs to run inside Docker using `CI_JOB_NAME` as the image unless `IMAGE` is already set.

## Dependencies
It depends on `jq`, shared platform helpers, GitHub environment command files, and job naming conventions from `jobs.yml`.

## Integration Points
It feeds `run-build-from-ci.sh`, `src/ci/run.sh`, and Docker runner behavior through derived environment variables.

## Risks
Malformed `EXTRA_VARIABLES` fails the job. Job-name conventions are policy; renames can affect deployment or Docker image selection.

## Test/Build Signals
Signals are log messages about added variables, dist builder detection, and Docker image selection.
