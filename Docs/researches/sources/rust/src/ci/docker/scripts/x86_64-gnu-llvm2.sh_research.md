# Research: sources/rust/src/ci/docker/scripts/x86_64-gnu-llvm2.sh

## Purpose
This script defines the second shard for x86_64 GNU LLVM CI jobs.

## Important APIs/Data Structures
It delegates to `/scripts/stage_2_test_set1.sh`, then runs i686 `mir-opt` and UI `--pass=check` tests.

## Control Flow
The script executes the first generic stage-2 shard, then runs targeted 32-bit MIR-opt tests and UI check-mode tests via `../x` and `../x.ps1`.

## Dependencies
It depends on the generic stage shard script, Rust bootstrap, PowerShell script frontend compatibility on Linux, and i686 target support.

## Integration Points
`jobs.yml` assigns this script to `x86_64-gnu-llvm-21-2` and `x86_64-gnu-llvm-22-2`, complementing the other LLVM shards.

## Risks
Overlap with `stage_2_test_set1.sh` or other LLVM shard scripts can waste CI time. Missing i686 setup causes targeted tests to fail.

## Test/Build Signals
Signals are successful stage-2 shard completion plus passing i686 MIR-opt and UI check-pass tests.
