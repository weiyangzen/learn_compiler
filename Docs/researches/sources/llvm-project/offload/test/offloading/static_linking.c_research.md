# Research: sources/llvm-project/offload/test/offloading/static_linking.c

## Purpose
This file is a lit regression test for offload behavior when runtime pieces are statically linked.

## Important APIs and Data Structures
- Includes: `#include <stdio.h>`
- Key directives: `declare target(x)`; `target map(from : value)`
- Local functions: `int foo() {`; `int main() {`

## Control Flow
The entry point initializes small scalar or array inputs, executes the OpenMP offload/directive sequence (declare target(x), target map(from : value)), then validates host-visible output through assertions, `printf` lines, or FileCheck expectations.

## Dependencies
- LLVM lit offload substitutions: `%libomptarget-compile-generic`, `%t`, `%libomptarget-run-generic`, `%fcheck-generic`.
- Header dependencies come from `#include <stdio.h>`.

## Integration Points
Integrates a focused OpenMP language construct with Clang offload compilation, libomptarget mapping/launch behavior, target plugin execution, and LLVM lit/FileCheck validation.

## Risks
- The main risk is a regression in lowering, mapping, or runtime synchronization that still compiles but changes the expected FileCheck output or final scalar values.

## Test/Build Signals
- RUN pipeline: `%libomptarget-compile-generic -DLIBRARY -c -o %t.o` | `ar rcs %t.a %t.o` | `%libomptarget-compile-generic %t.a && %libomptarget-run-generic 2>&1 | %fcheck-generic`.
- FileCheck/output signals include `CHECK: PASS`.
