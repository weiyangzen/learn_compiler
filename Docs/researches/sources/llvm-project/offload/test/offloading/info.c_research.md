# Research: sources/llvm-project/offload/test/offloading/info.c

## Purpose
This file is a lit regression test for `LIBOMPTARGET_INFO` diagnostic output for mapping, kernel launch, and declaration metadata. Local source comments describe the scenario as: FIXME: Fails due to optimized debugging in 'ptxas'.

## Important APIs and Data Structures
- Includes: `#include <omp.h>`, `#include <stdio.h>`
- Key directives: `declare target`; `end declare target`; `target data map(alloc : A[0 : N]) \`; `target firstprivate(val)`; `target`
- Local functions: `int main() {`

## Control Flow
The entry point initializes small scalar or array inputs, executes the OpenMP offload/directive sequence (declare target, end declare target, target data map(alloc : A[0 : N])                           , target firstprivate(val)), then validates host-visible output through assertions, `printf` lines, or FileCheck expectations.

## Dependencies
- LLVM lit offload substitutions: `%libomptarget-compile-generic`, `%libomptarget-run-generic`, `%fcheck-generic`, `%libomptarget-run-amdgcn-amd-amdhsa`, `%fcheck-amdgcn-amd-amdhsa`.
- Header dependencies come from `#include <omp.h>`, `#include <stdio.h>`.
- Info-output checks require `LIBOMPTARGET_INFO` runtime diagnostics.

## Integration Points
Integrates a focused OpenMP language construct with Clang offload compilation, libomptarget mapping/launch behavior, target plugin execution, and LLVM lit/FileCheck validation.

## Risks
- Target-specific gates in the RUN metadata indicate known backend limitations or expected failures.

## Test/Build Signals
- RUN pipeline: `%libomptarget-compile-generic \` | `-gline-tables-only -fopenmp-extensions` | `env LIBOMPTARGET_INFO=63 %libomptarget-run-generic 2>&1 | \` | `%fcheck-generic -allow-empty -check-prefixes=INFO` | `env LIBOMPTARGET_INFO=63 %libomptarget-run-amdgcn-amd-amdhsa 2>&1 | \` | `%fcheck-amdgcn-amd-amdhsa -allow-empty -check-prefixes=INFO,AMDGPU`.
- Unsupported configurations: `nvptx64-nvidia-cuda-LTO`.
- Pass/fail is primarily the process exit status and any lit-level command failure.
