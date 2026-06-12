# Research: sources/llvm-project/offload/test/sanitizer/kernel_trap.cpp

## Purpose
This file is a lit regression test for offload sanitizer reporting for target kernels interrupted by a trap instruction. Local source comments describe the scenario as: https://github.com/llvm/llvm-project/issues/182119

## Important APIs and Data Structures
- Key directives: `target`
- Data/type declarations: `struct S {};`; `template <typename T> void cxx_function_name(int I, T *) {`; `struct S s;`
- Local functions: `template <typename T> void cxx_function_name(int I, T *) {`; `int main(void) {`

## Control Flow
The program allocates or launches enough offload work to create the invalid condition, then intentionally triggers a runtime failure under `%not --crash`. FileCheck validates the sanitizer diagnostic, allocation or launch trace, and debug versus non-debug location reporting.

## Dependencies
- LLVM lit offload substitutions: `%libomptarget-compilexx-generic`, `%not`, `%libomptarget-run-generic`, `%fcheck-generic`.
- Kernel trace validation depends on `OFFLOAD_TRACK_NUM_KERNEL_LAUNCH_TRACES` to bound printed launch history.

## Integration Points
Integrates OpenMP target API misuse or kernel failure with offload sanitizer diagnostics, allocation tracking, kernel launch tracking, and FileCheck-based crash-output validation.

## Risks
- Diagnostics depend on crash timing, allocation trace history, debug info, and backend-specific fault reporting.
- Target-specific gates in the RUN metadata indicate known backend limitations or expected failures.

## Test/Build Signals
- RUN pipeline: `%libomptarget-compilexx-generic` | `%not --crash env -u LLVM_DISABLE_SYMBOLIZATION OFFLOAD_TRACK_NUM_KERNEL_LAUNCH_TRACES=1 %libomptarget-run-generic 2>&1 | %fcheck-generic --check-prefixes=CHECK,TRACE,NDEBG` | `%not --crash %libomptarget-run-generic 2>&1 | %fcheck-generic --check-prefixes=CHECK` | `%libomptarget-compilexx-generic -g` | `%not --crash env -u LLVM_DISABLE_SYMBOLIZATION OFFLOAD_TRACK_NUM_KERNEL_LAUNCH_TRACES=1 %libomptarget-run-generic 2>&1 | %fcheck-generic --check-prefixes=CHECK,TRACE,DEBUG` | `%not --crash %libomptarget-run-generic 2>&1 | %fcheck-generic --check-prefixes=CHECK`.
- Unsupported configurations: `nvptx64-nvidia-cuda`, `nvptx64-nvidia-cuda-LTO`, `aarch64-unknown-linux-gnu`, `x86_64-unknown-linux-gnu`, `s390x-ibm-linux-gnu`, `intelgpu`.
- FileCheck/output signals include `CHECK: OFFLOAD ERROR: Kernel 'omp target in void cxx_function_name<S>(int, S*) @ [[LINE:[0-9]+]] (__omp_offloading_{{.*}}__Z17cxx_function_n`; `CHECK: OFFLOAD ERROR: execution interrupted by hardware trap instruction`.
