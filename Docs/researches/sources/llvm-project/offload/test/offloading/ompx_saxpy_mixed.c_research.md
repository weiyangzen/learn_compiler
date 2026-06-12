# Research: sources/llvm-project/offload/test/offloading/ompx_saxpy_mixed.c

## Purpose
This file is a lit regression test for mixed regular OpenMP and `ompx_bare` SAXPY-style execution.

## Important APIs and Data Structures
- Includes: `#include <math.h>`, `#include <omp.h>`, `#include <ompx.h>`, `#include <stdio.h>`, `#include <stdlib.h>`
- Key directives: `target data map(to : X [0:N]) map(Y [0:N])`; `target teams num_teams(NT) thread_limit(TL)`; `parallel`
- Local functions: `int main(int argc, char **argv) {`

## Control Flow
The entry point initializes small scalar or array inputs, executes the OpenMP offload/directive sequence (target data map(to : X [0:N]) map(Y [0:N]), target teams num_teams(NT) thread_limit(TL), parallel), then validates host-visible output through assertions, `printf` lines, or FileCheck expectations.

## Dependencies
- LLVM lit offload substitutions: `%libomptarget-compileopt-run-and-check-generic`.
- Header dependencies come from `#include <math.h>`, `#include <omp.h>`, `#include <ompx.h>`, `#include <stdio.h>`, `#include <stdlib.h>`.
- The test is gated to GPU-capable configurations.

## Integration Points
Integrates Clang OpenMP extension lowering for `ompx` constructs with device runtime coordinate, ballot, shuffle, and bare-kernel support.

## Risks
- Allocation tests are sensitive to pointer kind, device number, and runtime ownership rules.
- Target-specific gates in the RUN metadata indicate known backend limitations or expected failures.

## Test/Build Signals
- RUN pipeline: `%libomptarget-compileopt-run-and-check-generic`.
- Required features: `gpu`.
- Expected-failure metadata: `intelgpu`.
- FileCheck/output signals include `CHECK: Max error: 0.00`.
