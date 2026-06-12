# Research: sources/llvm-project/offload/test/offloading/ompx_coords.c

## Purpose
This file is a lit regression test for OpenMP extension coordinate APIs for teams, warps, lanes, and threads.

## Important APIs and Data Structures
- Includes: `#include <omp.h>`, `#include <ompx.h>`, `#include <stdio.h>`, `#include <stdlib.h>`, `#include <string.h>`
- Key directives: `target data map(tofrom : X [0:N])`; `target teams num_teams(NT) thread_limit(TL)`; `parallel`
- Data/type declarations: `struct info {`; `struct info *X = (struct info *)malloc(sizeof(*X) * N);`
- Local functions: `int main(int argc, char **argv) {`

## Control Flow
The entry point initializes small scalar or array inputs, executes the OpenMP offload/directive sequence (target data map(tofrom : X [0:N]), target teams num_teams(NT) thread_limit(TL), parallel), then validates host-visible output through assertions, `printf` lines, or FileCheck expectations.

## Dependencies
- LLVM lit offload substitutions: `%libomptarget-compileopt-run-and-check-generic`.
- Header dependencies come from `#include <omp.h>`, `#include <ompx.h>`, `#include <stdio.h>`, `#include <stdlib.h>`, `#include <string.h>`.
- The test is gated to GPU-capable configurations.

## Integration Points
Integrates Clang OpenMP extension lowering for `ompx` constructs with device runtime coordinate, ballot, shuffle, and bare-kernel support.

## Risks
- Allocation tests are sensitive to pointer kind, device number, and runtime ownership rules.

## Test/Build Signals
- RUN pipeline: `%libomptarget-compileopt-run-and-check-generic`.
- Required features: `gpu`.
- FileCheck/output signals include `CHECK: OK`.
