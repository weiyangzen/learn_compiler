# Research: sources/llvm-project/offload/test/tools/omp-kernel-replay/record-replay-diff-threads.cpp

## Purpose
Record/replay test that keeps recorded team count but varies replay thread count.

## Important APIs/data structures
Uses an OpenMP teams loop with `num_teams(256) thread_limit(128)` and `%omp-kernel-replay --num-threads` overrides.

## Control flow
Records and validates an elementwise kernel, then replays the same JSON with default threads and explicit thread counts of 1, 32, and 64.

## Dependencies
Depends on OpenMP offload C++ compilation, libomptarget record/replay mode, filesystem sidecar records, `%omp-kernel-replay`, GPU availability, and FileCheck.

## Integration points
Integrated with libomptarget record/replay tests and validates the `llvm-omp-kernel-replay` tool against recorded kernel artifacts.

## Risks
Replay override validation must allow thread counts within metadata limits while preserving deterministic output.

## Test/build signals
Lit expects `PASS` from the original run and successful replay verification for default and three thread-count overrides.

## Source notes
This report covers only `sources/llvm-project/offload/test/tools/omp-kernel-replay/record-replay-diff-threads.cpp` (46 source lines) from work item `group_006395`.
