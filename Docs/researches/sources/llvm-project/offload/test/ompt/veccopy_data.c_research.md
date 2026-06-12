# Research: sources/llvm-project/offload/test/ompt/veccopy_data.c

## Purpose
This file is a lit regression test for OMPT callback coverage for vector-copy offload, data mapping, and kernel submission.

## Important APIs and Data Structures
- Includes: `#include <omp.h>`, `#include <stdio.h>`, `#include "callbacks.h"`, `#include "register_emi.h"`
- OpenMP/OMPT runtime symbols: `ompt_scope_begin`, `ompt_scope_end`, `ompt_target`, `ompt_target_data_alloc`, `ompt_target_data_delete`, `ompt_target_data_transfer_from_device`, `ompt_target_data_transfer_to_device`, `ompt_target_enter_data`, `ompt_target_exit_data`, `ompt_target_update`
- Key directives: `* target [data enter / data exit / update]`; `declare target`; `end declare target`; `target enter data map(to : a)`; `target parallel for`; `target exit data map(from : a)`; `target parallel for map(alloc : c)`; `target update from(c) nowait`
- Local functions: `int main() {`
- Callback/helper macros: `#define N 100000`

## Control Flow
The entry point initializes small scalar or array inputs, executes the OpenMP offload/directive sequence (* target [data enter / data exit / update], declare target, end declare target, target enter data map(to : a)), then validates host-visible output through assertions, `printf` lines, or FileCheck expectations.

## Dependencies
- LLVM lit offload substitutions: `%libomptarget-compile-run-and-check-generic`.
- Header dependencies come from `#include <omp.h>`, `#include <stdio.h>`, `#include "callbacks.h"`, `#include "register_emi.h"`.
- OMPT tests depend on `omp-tools.h`, the callback-printing helper, and the selected registration header.
- The test is gated to GPU-capable configurations.

## Integration Points
Integrates libomptarget operations with the OMPT tooling interface. Registration headers select which callback ABI is active, while test sources use target API calls or kernels to force callback delivery.

## Risks
- Callback ordering and availability can vary with EMI versus non-EMI registration and with whether device initialization is allowed.
- Asynchronous execution can hide ordering bugs unless synchronization and dependency edges are preserved exactly.

## Test/Build Signals
- RUN pipeline: `%libomptarget-compile-run-and-check-generic`.
- Required features: `ompt`, `gpu`.
- FileCheck/output signals include `CHECK-NOT: Callback Target EMI:`; `CHECK-NOT: device_num=-1`; `CHECK: Callback Init:`; `CHECK: Callback Load:`; `CHECK: Callback Target EMI: kind=ompt_target_enter_data endpoint=ompt_scope_begin` plus 30 additional check lines.
