# Research: sources/rust/src/ci/docker/scripts/stage_2_test_set1.sh

## Purpose
This script runs the first stage-2 test shard for Linux CI jobs.

## Important APIs/Data Structures
It conditionally sets `SKIP_TIDY="--skip tidy"` when `PR_CI_JOB=1`. The main command is `../x.py --stage 2 test` with skips for `compiler` and `src`.

## Control Flow
It enables tracing, optionally skips tidy in PR CI, then runs the stage-2 test command for the shard that excludes compiler and source-tree tests.

## Dependencies
It depends on Bash, Rust bootstrap `x.py`, and a working build directory layout where `../x.py` is valid.

## Integration Points
`jobs.yml` assigns this script to split i686, aarch64, and other large test jobs into parallel shards.

## Risks
The skip set must remain complementary with `stage_2_test_set2.sh`; otherwise tests can be missed or duplicated. PR-specific tidy skipping relies on a separate tidy job.

## Test/Build Signals
The direct signal is successful `x.py --stage 2 test` completion for this shard.
