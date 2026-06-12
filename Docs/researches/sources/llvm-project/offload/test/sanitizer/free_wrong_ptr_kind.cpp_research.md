# Research: sources/llvm-project/offload/test/sanitizer/free_wrong_ptr_kind.cpp

## Purpose
This file is a lit regression test for offload sanitizer diagnostics for freeing an allocation with the wrong pointer-kind API.

## Important APIs and Data Structures
- Includes: `#include <omp.h>`
- OpenMP/OMPT runtime symbols: `llvm_omp_target_alloc_shared`, `llvm_omp_target_free_host`
- Local functions: `int main(void) {`

## Control Flow
The program allocates or launches enough offload work to create the invalid condition, then intentionally triggers a runtime failure under `%not --crash`. FileCheck validates the sanitizer diagnostic, allocation or launch trace, and debug versus non-debug location reporting.

## Dependencies
- LLVM lit offload substitutions: `%libomptarget-compileoptxx-generic`, `%not`, `%libomptarget-run-generic`, `%fcheck-generic`.
- Header dependencies come from `#include <omp.h>`.
- Sanitizer trace validation depends on `OFFLOAD_TRACK_ALLOCATION_TRACES=1` and symbolization settings in the RUN lines.

## Integration Points
Integrates OpenMP target API misuse or kernel failure with offload sanitizer diagnostics, allocation tracking, kernel launch tracking, and FileCheck-based crash-output validation.

## Risks
- Diagnostics depend on crash timing, allocation trace history, debug info, and backend-specific fault reporting.
- Allocation tests are sensitive to pointer kind, device number, and runtime ownership rules.
- Target-specific gates in the RUN metadata indicate known backend limitations or expected failures.

## Test/Build Signals
- RUN pipeline: `%libomptarget-compileoptxx-generic` | `%not --crash env -u LLVM_DISABLE_SYMBOLIZATION OFFLOAD_TRACK_ALLOCATION_TRACES=1 %libomptarget-run-generic 2>&1 | %fcheck-generic --check-prefixes=CHECK,NDEBG` | `%libomptarget-compileoptxx-generic -g` | `%not --crash env -u LLVM_DISABLE_SYMBOLIZATION OFFLOAD_TRACK_ALLOCATION_TRACES=1 %libomptarget-run-generic 2>&1 | %fcheck-generic --check-prefixes=CHECK,DEBUG`.
- Unsupported configurations: `aarch64-unknown-linux-gnu`, `x86_64-unknown-linux-gnu`, `s390x-ibm-linux-gnu`.
- FileCheck/output signals include `CHECK: OFFLOAD ERROR: deallocation requires pinned host memory but allocation was managed memory: 0x`; `CHECK: dataDelete`; `CHECK: llvm_omp_target_free_host`; `CHECK: Last allocation of size 8 -> device pointer`; `CHECK: dataAlloc` plus 1 additional check lines.
