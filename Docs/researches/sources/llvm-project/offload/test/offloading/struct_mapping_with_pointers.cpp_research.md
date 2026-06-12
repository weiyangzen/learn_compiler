# Research: sources/llvm-project/offload/test/offloading/struct_mapping_with_pointers.cpp

## Purpose
This file is a lit regression test for mapping of C++ structs that contain pointer members and pointee storage.

## Important APIs and Data Structures
- Includes: `#include <stdio.h>`, `#include <stdlib.h>`
- Key directives: `target enter data map(to : dat.datum[ : 10]) \`; `target`; `target exit data map(from : dat)`
- Data/type declarations: `struct Descriptor {`
- Local functions: `int main() {`

## Control Flow
The entry point initializes small scalar or array inputs, executes the OpenMP offload/directive sequence (target enter data map(to : dat.datum[ : 10])                , target, target exit data map(from : dat)), then validates host-visible output through assertions, `printf` lines, or FileCheck expectations.

## Dependencies
- LLVM lit offload substitutions: `%libomptarget-compilexx-generic`, `%libomptarget-run-generic`, `%fcheck-generic`.
- Header dependencies come from `#include <stdio.h>`, `#include <stdlib.h>`.
- Debug-output checks require a libomptarget build with debug logging support.

## Integration Points
Integrates a focused OpenMP language construct with Clang offload compilation, libomptarget mapping/launch behavior, target plugin execution, and LLVM lit/FileCheck validation.

## Risks
- Allocation tests are sensitive to pointer kind, device number, and runtime ownership rules.
- Target-specific gates in the RUN metadata indicate known backend limitations or expected failures.

## Test/Build Signals
- RUN pipeline: `%libomptarget-compilexx-generic && env LIBOMPTARGET_DEBUG=1 %libomptarget-run-generic 2>&1 | %fcheck-generic`.
- Required features: `libomptarget-debug`.
- Unsupported configurations: `nvptx64-nvidia-cuda`, `nvptx64-nvidia-cuda-LTO`.
- FileCheck/output signals include `CHECK: omptarget --> Entry 0: Base=0x{{0*}}[[DAT_HST_PTR_BASE:.*]], Begin=0x{{0*}}[[DAT_HST_PTR_BASE]], Size=288, Type=0x{{0*}}1, Name=unkno`; `CHECK: omptarget --> Entry 1: Base=0x{{0*}}[[DATUM_HST_PTEE_BASE:.*]], Begin=0x{{0*}}[[DATUM_HST_PTEE_BASE]], Size=40, Type=0x{{0*}}1, Name=`; `CHECK: omptarget --> Entry 2: Base=0x{{0*}}[[DAT_HST_PTR_BASE]], Begin=0x{{0*}}[[DATUM_HST_PTEE_BASE]], Size=8, Type=0x{{0*}}4000, Name=unkn`; `CHECK: omptarget --> Entry 3: Base=0x{{0*}}[[MORE_DATUM_HST_PTEE_BASE:.*]], Begin=0x{{0*}}[[MORE_DATUM_HST_PTEE_BASE]], Size=80, Type=0x{{0*`; `CHECK: omptarget --> Entry 4: Base=0x{{0*}}[[MORE_DATUM_HST_PTR_BASE:.*]], Begin=0x{{0*}}[[MORE_DATUM_HST_PTEE_BASE]], Size=8, Type=0x{{0*}}` plus 30 additional check lines.
