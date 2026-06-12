# Research: sources/llvm-project/offload/test/sanitizer/free_host_ptr.c

## Purpose
This file is a lit regression test for offload sanitizer handling of attempts to free a non-device host pointer. Local source comments describe the scenario as: NDEBG:   main DEBUG:   main {{.*}}free_host_ptr.c:[[@LINE-5]]

## Important APIs and Data Structures
- Includes: `#include <omp.h>`
- OpenMP/OMPT runtime symbols: `omp_target_free`
- Local functions: `int main(void) {`

## Control Flow
The program allocates or launches enough offload work to create the invalid condition, then intentionally triggers a runtime failure under `%not --crash`. FileCheck validates the sanitizer diagnostic, allocation or launch trace, and debug versus non-debug location reporting.

## Dependencies
- LLVM lit offload substitutions: `%libomptarget-compileopt-generic`, `%not`, `%libomptarget-run-generic`, `%fcheck-generic`.
- Header dependencies come from `#include <omp.h>`.
- Sanitizer trace validation depends on `OFFLOAD_TRACK_ALLOCATION_TRACES=1` and symbolization settings in the RUN lines.

## Integration Points
Integrates OpenMP target API misuse or kernel failure with offload sanitizer diagnostics, allocation tracking, kernel launch tracking, and FileCheck-based crash-output validation.

## Risks
- Diagnostics depend on crash timing, allocation trace history, debug info, and backend-specific fault reporting.
- Target-specific gates in the RUN metadata indicate known backend limitations or expected failures.

## Test/Build Signals
- RUN pipeline: `%libomptarget-compileopt-generic` | `%not --crash env -u LLVM_DISABLE_SYMBOLIZATION OFFLOAD_TRACK_ALLOCATION_TRACES=1 %libomptarget-run-generic 2>&1 | %fcheck-generic --check-prefixes=CHECK,NDEBG` | `%libomptarget-compileopt-generic -g` | `%not --crash env -u LLVM_DISABLE_SYMBOLIZATION OFFLOAD_TRACK_ALLOCATION_TRACES=1 %libomptarget-run-generic 2>&1 | %fcheck-generic --check-prefixes=CHECK,DEBUG`.
- Unsupported configurations: `aarch64-unknown-linux-gnu`, `x86_64-unknown-linux-gnu`, `s390x-ibm-linux-gnu`.
- FileCheck/output signals include `CHECK: OFFLOAD ERROR: deallocation of non-allocated device memory: 0x`; `CHECK: dataDelete`.
