# Research: sources/llvm-project/offload/test/offloading/shared_lib_fp_mapping.c

## Purpose
This file is a lit regression test for function-pointer mapping when target code is built through a shared library flow.

## Important APIs and Data Structures
- Includes: `#include <stdio.h>`
- Key directives: `target map(from : x)`
- Data/type declarations: `typedef int (*fp_t)(void);`
- Local functions: `int main() {`

## Control Flow
The entry point initializes small scalar or array inputs, executes the OpenMP offload/directive sequence (target map(from : x)), then validates host-visible output through assertions, `printf` lines, or FileCheck expectations.

## Dependencies
- LLVM lit offload substitutions: `%t`, `%clang-generic`, `%S`, `%libomptarget-compile-generic`, `%fcheck-generic`.
- Header dependencies come from `#include <stdio.h>`.
- Info-output checks require `LIBOMPTARGET_INFO` runtime diagnostics.

## Integration Points
Integrates a focused OpenMP language construct with Clang offload compilation, libomptarget mapping/launch behavior, target plugin execution, and LLVM lit/FileCheck validation.

## Risks
- Target-specific gates in the RUN metadata indicate known backend limitations or expected failures.

## Test/Build Signals
- RUN pipeline: `mkdir -p %t.testdir` | `%clang-generic -fPIC -shared %S/../Inputs/declare_indirect_func.c -o %t.testdir/libslfm.so  -fopenmp-version=51` | `%libomptarget-compile-generic -rpath %t.testdir -L %t.testdir -l slfm -o %t  -fopenmp-version=51` | `env LIBOMPTARGET_INFO=32 %t 2>&1 | %fcheck-generic`.
- Expected-failure metadata: `intelgpu`.
- FileCheck/output signals include `CHECK: Copying data from device to host, {{.*}} Size=8`; `CHECK: Copying data from device to host, {{.*}} Size=4`; `CHECK: 42`.
