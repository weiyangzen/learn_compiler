# Research: sources/llvm-project/offload/test/offloading/target_map_for_member_data.cpp

## Purpose
This file is a lit regression test for mapping of class or struct member data in target regions.

## Important APIs and Data Structures
- Key directives: `target map(D.a) map(D.b[ : 2])`
- Data/type declarations: `struct DataTy {`
- Local functions: `int main(int argc, char **argv) {`

## Control Flow
The entry point initializes small scalar or array inputs, executes the OpenMP offload/directive sequence (target map(D.a) map(D.b[ : 2])), then validates host-visible output through assertions, `printf` lines, or FileCheck expectations.

## Dependencies
- LLVM lit offload substitutions: `%libomptarget-compilexx-generic`, `%libomptarget-run-generic`, `%fcheck-generic`.
- Debug-output checks require a libomptarget build with debug logging support.

## Integration Points
Integrates a focused OpenMP language construct with Clang offload compilation, libomptarget mapping/launch behavior, target plugin execution, and LLVM lit/FileCheck validation.

## Risks
- The main risk is a regression in lowering, mapping, or runtime synchronization that still compiles but changes the expected FileCheck output or final scalar values.

## Test/Build Signals
- RUN pipeline: `%libomptarget-compilexx-generic && env LIBOMPTARGET_DEBUG=1 %libomptarget-run-generic 2>&1 | %fcheck-generic`.
- Required features: `libomptarget-debug`.
- FileCheck/output signals include `CHECK: omptarget --> Entry 0: Base=[[DAT_HST_PTR_BASE:0x.*]], Begin=[[DAT_HST_PTR_BASE]], Size=12`; `CHECK: omptarget --> Entry 1: Base=[[DAT_HST_PTR_BASE]], Begin=[[DAT_HST_PTR_BASE]], Size=4,`; `CHECK: omptarget --> Entry 2: Base=[[DAT_HST_PTR_BASE]], Begin=[[DATUM_HST_PTR_BASE:0x.*]], Size=8,`.
