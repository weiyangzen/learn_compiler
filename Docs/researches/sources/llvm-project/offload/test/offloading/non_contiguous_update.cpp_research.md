# Research: sources/llvm-project/offload/test/offloading/non_contiguous_update.cpp

## Purpose
This file is a lit regression test for debug decomposition of non-contiguous multidimensional target-update mappings. Local source comments describe the scenario as: Data structure definitions copied from OpenMP RTL. OpenMP RTL interfaces

## Important APIs and Data Structures
- Includes: `#include <cassert>`, `#include <cstdio>`, `#include <cstdlib>`
- Key directives: `// target update to(arr[0:2][1:3][1:2][:])`; `// target update to(darr[0:2:2][2:2][:2:2])`; `// target update to(darr[1:2:2][2:3])`
- Data/type declarations: `struct __tgt_target_non_contig {`; `enum tgt_map_type { OMP_TGT_MAPTYPE_NON_CONTIG = 0x100000000000 };`
- Local functions: `int main() {`

## Control Flow
The entry point initializes small scalar or array inputs, executes the OpenMP offload/directive sequence (// target update to(arr[0:2][1:3][1:2][:]), // target update to(darr[0:2:2][2:2][:2:2]), // target update to(darr[1:2:2][2:3])), then validates host-visible output through assertions, `printf` lines, or FileCheck expectations.

## Dependencies
- LLVM lit offload substitutions: `%libomptarget-compile-generic`, `%libomptarget-run-generic`, `%fcheck-generic`.
- Header dependencies come from `#include <cassert>`, `#include <cstdio>`, `#include <cstdlib>`.
- Debug-output checks require a libomptarget build with debug logging support.

## Integration Points
Integrates a focused OpenMP language construct with Clang offload compilation, libomptarget mapping/launch behavior, target plugin execution, and LLVM lit/FileCheck validation.

## Risks
- The main risk is a regression in lowering, mapping, or runtime synchronization that still compiles but changes the expected FileCheck output or final scalar values.

## Test/Build Signals
- RUN pipeline: `%libomptarget-compile-generic && env LIBOMPTARGET_DEBUG=1 %libomptarget-run-generic 2>&1 | %fcheck-generic -allow-empty -check-prefix=DEBUG`.
- Required features: `libomptarget-debug`.
- Pass/fail is primarily the process exit status and any lit-level command failure.
