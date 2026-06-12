# Research: sources/llvm-project/offload/test/tools/omp-kernel-replay/record-replay-basic.cpp

## Purpose
Basic record/replay integration test for a single OpenMP offload kernel.

## Important APIs/data structures
Uses `LIBOMPTARGET_RECORD`, `LIBOMPTARGET_RECORD_MEMSIZE`, `LIBOMPTARGET_RECORD_DIR`, and `%omp-kernel-replay --verify` around an OpenMP `target teams distribute parallel for` kernel.

## Control flow
Initializes 1000 elements, records a kernel that writes `10 + I`, validates the host sum, then replays the latest JSON record with verification enabled.

## Dependencies
Depends on OpenMP offload C++ compilation, libomptarget record/replay mode, filesystem sidecar records, `%omp-kernel-replay`, GPU availability, and FileCheck.

## Integration points
Integrated with libomptarget record/replay tests and validates the `llvm-omp-kernel-replay` tool against recorded kernel artifacts.

## Risks
Requires a GPU and depends on the recorder emitting JSON plus binary sidecar files in the expected directory. Replay must reproduce device memory exactly.

## Test/build signals
Lit expects `PASS`, finds the newest `*.json`, and verifies it with `%omp-kernel-replay --verify`.

## Source notes
This report covers only `sources/llvm-project/offload/test/tools/omp-kernel-replay/record-replay-basic.cpp` (43 source lines) from work item `group_006395`.
