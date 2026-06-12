# Research: sources/valgrind/helgrind/tests/tc05_simple_race.c

## Purpose
This test reproduces the classic Eraser-paper pattern: one shared variable is properly locked while another is raced.

## Important APIs/Data Structures
Globals `y` and `v` are counters; `mu` protects only `v`. Both parent and child increment `y` without locking and increment `v` under `mu`.

## Control Flow
The child locks `mu` around `v++` then writes `y`. The parent sleeps, writes `y`, then locks around `v++`, and joins.

## Dependencies
It depends on pthread mutexes, nanosleep, stdio, and stdlib.

## Integration Points
It tests Helgrind's ability to distinguish protected and unprotected variables in the same program.

## Risks
Sleep controls diagnostic ordering but not synchronization. The intended error is `y`, not `v`.

## Test/Build Signals
Expected stderr reports a race on `y` and no race on `v`.
