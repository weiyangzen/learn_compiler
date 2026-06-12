# Research: sources/rust/src/ci/docker/scripts/stage_2_test_set2.sh

## Purpose
This script runs the second stage-2 test shard for Linux CI jobs.

## Important APIs/Data Structures
It conditionally sets `SKIP_TIDY` for PR CI and `SKIP_RUST_ANALYZER` when `CI_JOB_NAME` contains `llvm-21`. The main command skips `tests`, coverage suites, `library`, and `tidyselftest`.

## Control Flow
The script configures conditional skips, then runs `../x.py --stage 2 test` with the shard's skip list.

## Dependencies
It depends on Bash, Rust bootstrap `x.py`, and CI environment variables `PR_CI_JOB` and `CI_JOB_NAME`.

## Integration Points
It complements `stage_2_test_set1.sh` and is referenced by multiple split jobs in `jobs.yml`, including LLVM and i686 shards.

## Risks
The LLVM 21 rust-analyzer skip is a targeted workaround and can mask regressions until removed. Shard boundaries must stay coordinated with other scripts.

## Test/Build Signals
Signals are successful completion of the stage-2 test command and expected skip messages in affected PR or LLVM 21 jobs.
