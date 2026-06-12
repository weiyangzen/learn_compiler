# Research: sources/llvm-project/offload/test/ompt/target_memcpy_emi.c

## Purpose
This file is a lit regression test for OMPT observation of explicit target memory-copy API callbacks. Local source comments describe the scenario as: Note: Zero value depicts an OFFLOAD_SUCCESS

## Important APIs and Data Structures
- Includes: `#include <omp.h>`, `#include <stdio.h>`, `#include <stdlib.h>`, `#include "callbacks.h"`, `#include "register_emi.h"`
- OpenMP/OMPT runtime symbols: `omp_get_default_device`, `omp_get_initial_device`, `omp_get_num_devices`, `omp_target_alloc`, `omp_target_free`, `omp_target_memcpy`, `ompt_scope_begin`, `ompt_scope_end`, `ompt_target_data_alloc`, `ompt_target_data_delete`, `ompt_target_data_transfer_from_device`, `ompt_target_data_transfer_to_device`
- Local functions: `int main(void) {`

## Control Flow
The file provides helper definitions used by including tests; runtime control flow is supplied by the test that includes this header.

## Dependencies
- LLVM lit offload substitutions: `%libomptarget-compile-run-and-check-generic`.
- Header dependencies come from `#include <omp.h>`, `#include <stdio.h>`, `#include <stdlib.h>`, `#include "callbacks.h"`, `#include "register_emi.h"`.
- OMPT tests depend on `omp-tools.h`, the callback-printing helper, and the selected registration header.
- The test is gated to GPU-capable configurations.

## Integration Points
Integrates libomptarget operations with the OMPT tooling interface. Registration headers select which callback ABI is active, while test sources use target API calls or kernels to force callback delivery.

## Risks
- Callback ordering and availability can vary with EMI versus non-EMI registration and with whether device initialization is allowed.
- Allocation tests are sensitive to pointer kind, device number, and runtime ownership rules.

## Test/Build Signals
- RUN pipeline: `%libomptarget-compile-run-and-check-generic`.
- Required features: `ompt`, `gpu`.
- FileCheck/output signals include `CHECK: Callback Init:`; `CHECK: Allocating Memory on Device`; `CHECK: Callback DataOp EMI: endpoint=ompt_scope_begin optype=ompt_target_data_alloc`; `CHECK-SAME: src_device_num=[[HOST:-1]]`; `CHECK-SAME: dest_device_num=[[DEVICE:[0-9]+]]` plus 15 additional check lines.
