# Research: sources/rust/src/ci/docker/scripts/x86_64-gnu-llvm3.sh

## Purpose
This script defines the third shard for x86_64 GNU LLVM CI jobs, focusing on stage-1 tests and size-optimization coverage.

## Important APIs/Data Structures
It uses `../x.py --stage 1 test`, skips tidy and linkchecker, targets i686 MIR-opt tests, and sets `RUSTFLAGS_NOT_BOOTSTRAP="--cfg feature=\"optimize_for_size\""` for core library tests.

## Control Flow
The script runs broad stage-1 tests excluding known problematic tools, runs i686 MIR-opt tests at stage 1, then reruns `library/std`, `library/alloc`, and `library/core` tests with size optimization cfg enabled.

## Dependencies
It depends on Python, Rust bootstrap `x.py`, i686 target support, and the Rust libraries under test.

## Integration Points
`jobs.yml` maps this to `x86_64-gnu-llvm-21-3` and `x86_64-gnu-llvm-22-3`, complementing other LLVM shards.

## Risks
Skipping linkchecker is justified by mixed old compiler/new library behavior, but it means this shard does not validate those links. Size-optimization cfg coverage is targeted, not exhaustive.

## Test/Build Signals
Signals are successful stage-1 test completion, passing i686 MIR-opt tests, and successful library tests under optimize-for-size cfg.
