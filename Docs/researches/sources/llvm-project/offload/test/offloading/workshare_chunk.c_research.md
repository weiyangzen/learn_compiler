# Research: sources/llvm-project/offload/test/offloading/workshare_chunk.c

## Purpose
This file is a lit regression test for worksharing chunk distribution inside offloaded target work.

## Important APIs and Data Structures
- Includes: `#include <omp.h>`, `#include <stdio.h>`
- OpenMP/OMPT runtime symbols: `omp_get_team_num`, `omp_get_thread_num`
- Key directives: `target parallel for map(from:A) num_threads(10) schedule(static, 2)`; `target teams distribute map(from:A) num_teams(10) \`; `target teams distribute parallel for map(from:A) \`; `target teams distribute parallel for map(from:A) num_teams(10) \`
- Local functions: `void print(int *A, int size) {`; `int main() {`

## Control Flow
The entry point initializes small scalar or array inputs, executes the OpenMP offload/directive sequence (target parallel for map(from:A) num_threads(10) schedule(sta, target teams distribute map(from:A) num_teams(10) \, target teams distribute parallel for map(from:A) \, target teams distribute parallel for map(from:A) \), then validates host-visible output through assertions, `printf` lines, or FileCheck expectations.

## Dependencies
- LLVM lit offload substitutions: `%libomptarget-compile-run-and-check-generic`, `%libomptarget-compileopt-run-and-check-generic`.
- Header dependencies come from `#include <omp.h>`, `#include <stdio.h>`.
- The test is gated to GPU-capable configurations.

## Integration Points
Integrates a focused OpenMP language construct with Clang offload compilation, libomptarget mapping/launch behavior, target plugin execution, and LLVM lit/FileCheck validation.

## Risks
- Target-specific gates in the RUN metadata indicate known backend limitations or expected failures.

## Test/Build Signals
- RUN pipeline: `%libomptarget-compile-run-and-check-generic` | `%libomptarget-compileopt-run-and-check-generic`.
- Required features: `gpu`.
- Expected-failure metadata: `intelgpu`.
- FileCheck/output signals include `CHECK: omp target parallel for thread chunk size 2`; `CHECK-NEXT: B0T0 B0T0 B0T1 B0T1 B0T2 B0T2 B0T3 B0T3 B0T4 B0T4`; `CHECK-SAME: B0T5 B0T5 B0T6 B0T6 B0T7 B0T7 B0T8 B0T8 B0T9 B0T9`; `CHECK-SAME: B0T0 B0T0 B0T1 B0T1 B0T2 B0T2 B0T3 B0T3 B0T4 B0T4`; `CHECK: omp target teams distribute block chunk size 2` plus 57 additional check lines.
