# Research: sources/llvm-project/offload/test/sanitizer/kernel_crash_many.c

## Purpose
This file is a lit regression test for bounded reporting of many recorded kernel launches after a device crash. Local source comments describe the scenario as: https://github.com/llvm/llvm-project/issues/182119

## Important APIs and Data Structures
- Includes: `#include <omp.h>`
- Key directives: `target`
- Local functions: `int main(void) {`

## Control Flow
The program allocates or launches enough offload work to create the invalid condition, then intentionally triggers a runtime failure under `%not --crash`. FileCheck validates the sanitizer diagnostic, allocation or launch trace, and debug versus non-debug location reporting.

## Dependencies
- LLVM lit offload substitutions: `%libomptarget-compile-generic`, `%not`, `%libomptarget-run-generic`, `%fcheck-generic`.
- Header dependencies come from `#include <omp.h>`.
- Kernel trace validation depends on `OFFLOAD_TRACK_NUM_KERNEL_LAUNCH_TRACES` to bound printed launch history.

## Integration Points
Integrates OpenMP target API misuse or kernel failure with offload sanitizer diagnostics, allocation tracking, kernel launch tracking, and FileCheck-based crash-output validation.

## Risks
- Diagnostics depend on crash timing, allocation trace history, debug info, and backend-specific fault reporting.
- Target-specific gates in the RUN metadata indicate known backend limitations or expected failures.

## Test/Build Signals
- RUN pipeline: `%libomptarget-compile-generic` | `%not --crash env -u LLVM_DISABLE_SYMBOLIZATION OFFLOAD_TRACK_NUM_KERNEL_LAUNCH_TRACES=24 %libomptarget-run-generic 2>&1 | %fcheck-generic --check-prefixes=CHECK,NDEBG` | `%libomptarget-compile-generic -g` | `%not --crash env -u LLVM_DISABLE_SYMBOLIZATION OFFLOAD_TRACK_NUM_KERNEL_LAUNCH_TRACES=16 %libomptarget-run-generic 2>&1 | %fcheck-generic --check-prefixes=CHECK,DEBUG`.
- Unsupported configurations: `nvptx64-nvidia-cuda`, `nvptx64-nvidia-cuda-LTO`, `aarch64-unknown-linux-gnu`, `x86_64-unknown-linux-gnu`, `s390x-ibm-linux-gnu`, `intelgpu`.
- FileCheck/output signals include `CHECK: Display 8 of the 8 last kernel launch traces`; `CHECK: Kernel 0: {{.*}} (__omp_offloading_{{.*}}_main_l[[@LINE-6]])`; `CHECK: launchKernel`; `CHECK: Kernel 1: {{.*}} (__omp_offloading_{{.*}}_main_l[[@LINE-15]])`; `CHECK: Kernel 2: {{.*}} (__omp_offloading_{{.*}}_main_l[[@LINE-20]])` plus 6 additional check lines.
