# Research: sources/llvm-project/offload/test/offloading/indirect_fp_mapping.c

## Purpose
This file is a lit regression test for OpenMP 5.1 indirect declare-target function-pointer mapping across host and device.

## Important APIs and Data Structures
- Includes: `#include <stdio.h>`
- Key directives: `declare target indirect to(square)`; `target map(from : fp)`; `target map(from : fp2)`; `target map(from : r)`
- Data/type declarations: `typedef int (*fp_t)(int);`
- Local functions: `int square(int x) { return x * x; }`; `int main() {`

## Control Flow
The entry point initializes small scalar or array inputs, executes the OpenMP offload/directive sequence (declare target indirect to(square), target map(from : fp), target map(from : fp2), target map(from : r)), then validates host-visible output through assertions, `printf` lines, or FileCheck expectations.

## Dependencies
- LLVM lit offload substitutions: `%libomptarget-compile-generic`, `%libomptarget-run-generic`, `%fcheck-generic`, `%libomptarget-compileopt-generic`.
- Header dependencies come from `#include <stdio.h>`.

## Integration Points
Integrates a focused OpenMP language construct with Clang offload compilation, libomptarget mapping/launch behavior, target plugin execution, and LLVM lit/FileCheck validation.

## Risks
- Target-specific gates in the RUN metadata indicate known backend limitations or expected failures.

## Test/Build Signals
- RUN pipeline: `%libomptarget-compile-generic -fopenmp-version=51` | `%libomptarget-run-generic | %fcheck-generic` | `%libomptarget-compileopt-generic -fopenmp-version=51` | `%libomptarget-run-generic | %fcheck-generic`.
- Expected-failure metadata: `intelgpu`.
- FileCheck/output signals include `CHECK: host: &square =`; `CHECK: device: &square = [[DEV_FP:.*]]`; `CHECK: device: fp2 = [[DEV_FP]]`; `CHECK: 17*17 = 289`.
