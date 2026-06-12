# Research: sources/llvm-project/offload/test/ompt/omp_api.c

## Purpose
This file is a lit regression test for OMPT callback coverage for OpenMP target allocation, association, and deallocation APIs.

## Important APIs and Data Structures
- Includes: `#include "omp.h"`, `#include <stdlib.h>`, `#include <string.h>`, `#include "callbacks.h"`, `#include "register_non_emi.h"`
- OpenMP/OMPT runtime symbols: `omp_get_default_device`, `omp_target_alloc`, `omp_target_associate_ptr`, `omp_target_disassociate_ptr`, `omp_target_free`, `ompt_target_data_alloc`, `ompt_target_data_associate`, `ompt_target_data_delete`, `ompt_target_data_disassociate`
- Local functions: `int main(int argc, char **argv) {`
- Callback/helper macros: `#define N 1024`

## Control Flow
The file provides helper definitions used by including tests; runtime control flow is supplied by the test that includes this header.

## Dependencies
- LLVM lit offload substitutions: `%libomptarget-compile-run-and-check-generic`.
- Header dependencies come from `#include "omp.h"`, `#include <stdlib.h>`, `#include <string.h>`, `#include "callbacks.h"`, `#include "register_non_emi.h"`.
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
- FileCheck/output signals include `CHECK: Callback Init:`; `CHECK: Callback DataOp: target_id=[[TARGET_ID:[0-9]+]] host_op_id=[[HOST_OP_ID:[0-9]+]] optype=ompt_target_data_alloc`; `CHECK: Callback DataOp: target_id=[[TARGET_ID:[0-9]+]] host_op_id=[[HOST_OP_ID:[0-9]+]] optype=ompt_target_data_associate`; `CHECK: Callback DataOp: target_id=[[TARGET_ID:[0-9]+]] host_op_id=[[HOST_OP_ID:[0-9]+]] optype=ompt_target_data_disassociate`; `CHECK: Callback DataOp: target_id=[[TARGET_ID:[0-9]+]] host_op_id=[[HOST_OP_ID:[0-9]+]] optype=ompt_target_data_delete` plus 1 additional check lines.
