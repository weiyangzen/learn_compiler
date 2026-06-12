# Research: sources/valgrind/massif/tests/peak.c

## Purpose
This fixture tests Massif's peak snapshot selection and `--peak-inaccuracy` behavior.

## Important APIs and Data Structures
- Uses `malloc` and `free`.
- Each loop allocates a 1600-byte block and then a 16-byte block.

## Control Flow
- `main` loops 20 times.
- In each iteration, pointer `p` is first assigned a leaked 1600-byte block, then overwritten with a 16-byte block that is freed.
- The comments describe expected peak behavior with `--peak-inaccuracy=1000`.

## Dependencies
- Depends only on libc allocation.
- Expected behavior depends on associated `peak` and `peak2` test settings.

## Integration Points
- Exercises `maybe_take_snapshot(Peak, ...)` on deallocation and the threshold for replacing prior peak snapshots.

## Risks
- The leaked 1600-byte allocations create monotonically increasing baseline memory; changing pointer handling changes peak progression.
- Peak-inaccuracy calculations must avoid suppressing required peaks or creating excessive peak snapshots.

## Test/Build Signals
- Passing output marks peak snapshots according to the configured inaccuracy threshold.
