# Research: sources/llvm-project/offload/test/offloading/ompx_bare.c

## Purpose
This file is a lit regression test for `ompx_bare` execution mode and low-level coordinate queries in target code.

## Important APIs and Data Structures
- Includes: `#include <assert.h>`, `#include <ompx.h>`, `#include <stdio.h>`, `#include <stdlib.h>`
- Key directives: `target teams ompx_bare num_teams(num_blocks) thread_limit(block_size) map(from: data[0:N])`
- Local functions: `int main(int argc, char *argv[]) {`

## Control Flow
The entry point initializes small scalar or array inputs, executes the OpenMP offload/directive sequence (target teams ompx_bare num_teams(num_blocks) thread_limit(bl), then validates host-visible output through assertions, `printf` lines, or FileCheck expectations.

## Dependencies
- LLVM lit offload substitutions: `%libomptarget-compile-generic`, `%libomptarget-run-generic`, `%fcheck-generic`.
- Header dependencies come from `#include <assert.h>`, `#include <ompx.h>`, `#include <stdio.h>`, `#include <stdlib.h>`.
- Info-output checks require `LIBOMPTARGET_INFO` runtime diagnostics.
- The test is gated to GPU-capable configurations.

## Integration Points
Integrates Clang OpenMP extension lowering for `ompx` constructs with device runtime coordinate, ballot, shuffle, and bare-kernel support.

## Risks
- Allocation tests are sensitive to pointer kind, device number, and runtime ownership rules.

## Test/Build Signals
- RUN pipeline: `%libomptarget-compile-generic` | `env LIBOMPTARGET_INFO=63 %libomptarget-run-generic 2>&1 | \` | `%fcheck-generic`.
- Required features: `gpu`.
- FileCheck/output signals include `CHECK: PluginInterface device 0 info: Launching kernel`; `CHECK-SAME: __omp_offloading_{{.*}} with [64,1,1] blocks and [64,1,1]`; `CHECK-SAME: threads in BARE mode`; `CHECK: PASS`.
