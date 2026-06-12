# Research: sources/rust/src/ci/docker/scripts/i686-gnu-nopt-2.sh

## Purpose
This script defines the second CI shard for the `i686-gnu-nopt` builder, combining a non-optimized standard library test with the generic second stage-2 test set.

## Important APIs/Data Structures
The important command is `python3 ../x.py test --stage 1 --set rust.optimize=false library/std`, followed by `/scripts/stage_2_test_set2.sh`.

## Control Flow
With tracing and immediate failure enabled, it runs the stage 1 non-optimized `library/std` tests. If those pass, it delegates to the broader stage 2 shard script.

## Dependencies
It depends on Python 3, Rust bootstrap `x.py`, a prepared i686 GNU Docker environment, and the `stage_2_test_set2.sh` script.

## Integration Points
`jobs.yml` maps the `i686-gnu-nopt-2` CI job to this script via `DOCKER_SCRIPT`, splitting work with `i686-gnu-nopt-1`.

## Risks
Failures in the first command prevent the broader shard from running. The script assumes it is invoked from a directory where `../x.py` and `/scripts` are valid.

## Test/Build Signals
Signals are passing non-optimized stage 1 `library/std` tests and successful completion of the delegated stage 2 shard.
