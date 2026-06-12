# Research: sources/llvm-project/offload/test/offloading/mandatory_but_no_devices.c

## Purpose
This file is a lit regression test for mandatory offload failure behavior when the requested target plugin has no visible devices. Local source comments describe the scenario as: Check that mandatory offloading causes various offloading directives to fail when omp_get_num_devices() == 0 even if the requested device is the initial device.  This behavior is proposed for OpenMP 5.2 in OpenMP spec github

## Important APIs and Data Structures
- Includes: `#include <omp.h>`, `#include <stdio.h>`
- OpenMP/OMPT runtime symbols: `omp_get_initial_device`, `omp_get_num_devices`
- Key directives: `DIR device(omp_get_initial_device())`
- Local functions: `int main(void) {`

## Control Flow
The entry point initializes small scalar or array inputs, executes the OpenMP offload/directive sequence (DIR device(omp_get_initial_device())), then validates host-visible output through assertions, `printf` lines, or FileCheck expectations.

## Dependencies
- LLVM lit offload substitutions: `%libomptarget-compile-amdgcn-amd-amdhsa`, `%libomptarget-run-fail-amdgcn-amd-amdhsa`, `%fcheck-amdgcn-amd-amdhsa`, `%libomptarget-compile-nvptx64-nvidia-cuda`, `%libomptarget-run-fail-nvptx64-nvidia-cuda`, `%fcheck-nvptx64-nvidia-cuda`.
- Header dependencies come from `#include <omp.h>`, `#include <stdio.h>`.

## Integration Points
Integrates a focused OpenMP language construct with Clang offload compilation, libomptarget mapping/launch behavior, target plugin execution, and LLVM lit/FileCheck validation.

## Risks
- The main risk is a regression in lowering, mapping, or runtime synchronization that still compiles but changes the expected FileCheck output or final scalar values.

## Test/Build Signals
- RUN pipeline: `%libomptarget-compile-amdgcn-amd-amdhsa -DDIR=target` | `env OMP_TARGET_OFFLOAD=mandatory ROCR_VISIBLE_DEVICES= \` | `%libomptarget-run-fail-amdgcn-amd-amdhsa 2>&1 | \` | `%fcheck-amdgcn-amd-amdhsa` | `%libomptarget-compile-amdgcn-amd-amdhsa -DDIR='target teams'` | `env OMP_TARGET_OFFLOAD=mandatory ROCR_VISIBLE_DEVICES= \` plus 58 more RUN steps.
- FileCheck/output signals include `CHECK: omptarget fatal error 1: failure of target construct while offloading is mandatory`.
