# Research: sources/ninja/src/hash_collision_bench.cc

## Purpose

Stress-tests the command hash used by build-log entries by generating many random command strings and looking for hash collisions.

## Important APIs/Data Structures

Defines helper `random`, `RandomCommand`, allocates command and hash arrays, calls `BuildLog::LogEntry::HashCommand`, sorts pairs, and compares equal-hash commands.

## Control Flow

The benchmark generates twenty million random commands, hashes each, sorts by hash value, then scans adjacent pairs for same-hash different-string collisions and prints any collisions plus a count.

## Dependencies

Depends on `build_log.h`, stdlib, time, algorithm, and C string comparison.

## Integration Points

Provides an empirical confidence check for command-hash collision risk in `.ninja_log` dirty checking.

## Risks

It intentionally leaks large allocations to avoid destructor cost and can consume significant memory/time. Random generation is not deterministic unless the seed is controlled externally.

## Test/Build Signals

Build and run as a benchmark-style executable; signal is the printed collision count after the configured number of runs.
