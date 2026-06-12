# Research: sources/llvm-project/offload/test/tools/omp-kernel-replay/record-replay-diff-teams-threads.cpp

## Purpose
Record/replay test that replays one recorded kernel with alternative team and thread counts inside the recorded limits.

## Important APIs/data structures
Uses an OpenMP target teams loop with `thread_limit(128)` and `%omp-kernel-replay --verify --num-teams=... --num-threads=...` overrides.

## Control flow
Records a simple elementwise kernel, validates the normal run, then replays the same JSON with default launch shape and several explicit team/thread combinations.

## Dependencies
Depends on OpenMP offload C++ compilation, libomptarget record/replay mode, filesystem sidecar records, `%omp-kernel-replay`, GPU availability, and FileCheck.

## Integration points
Integrated with libomptarget record/replay tests and validates the `llvm-omp-kernel-replay` tool against recorded kernel artifacts.

## Risks
Only kernels whose behavior is independent of launch decomposition should pass this test; failures indicate either bad replay argument handling or an invalid override range.

## Test/build signals
Lit verifies replay with default settings plus `1x1`, `2x32`, and `32x64` launch overrides.

## Source notes
This report covers only `sources/llvm-project/offload/test/tools/omp-kernel-replay/record-replay-diff-teams-threads.cpp` (46 source lines) from work item `group_006395`.
