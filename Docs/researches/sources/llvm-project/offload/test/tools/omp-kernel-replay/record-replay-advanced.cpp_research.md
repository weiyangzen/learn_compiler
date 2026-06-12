# Research: sources/llvm-project/offload/test/tools/omp-kernel-replay/record-replay-advanced.cpp

## Purpose
Advanced record/replay integration test covering multiple kernels, mapped target data, and a declared target global.

## Important APIs/data structures
Uses `#pragma omp declare target` global `GlobalSum`, target data mapping, teams loops with explicit `num_teams`/`thread_limit`, and replay verification for three recorded JSON files.

## Control flow
First kernel fills data, second single-thread target accumulates into `GlobalSum`, host validates `Sum`, third kernel writes `GlobalSum` back to every element, and host validates the final aggregate.

## Dependencies
Depends on OpenMP offload C++ compilation, libomptarget record/replay mode, filesystem sidecar records, `%omp-kernel-replay`, GPU availability, and FileCheck.

## Integration points
Integrated with libomptarget record/replay tests and validates the `llvm-omp-kernel-replay` tool against recorded kernel artifacts.

## Risks
Global state and multiple records make ordering important; the test assumes the newest three JSON records correspond to the three kernels and that replay restores globals correctly.

## Test/build signals
Checks two `PASS` lines and verifies each of the three newest JSON records with `%omp-kernel-replay --verify`.

## Source notes
This report covers only `sources/llvm-project/offload/test/tools/omp-kernel-replay/record-replay-advanced.cpp` (71 source lines) from work item `group_006395`.
