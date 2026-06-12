# Research: sources/llvm-project/offload/test/ompt/callbacks.h

## Purpose
This file is a lit regression test for shared OMPT callback-printing helpers used by offload OMPT tests. Local source comments describe the scenario as: Tool related code below

## Important APIs and Data Structures
- Includes: `#include <assert.h>`, `#include <stdio.h>`, `#include <stdlib.h>`, `#include <omp-tools.h>`
- OpenMP/OMPT runtime symbols: `ompt_data_t`, `ompt_device_t`, `ompt_function_lookup_t`, `ompt_id_t`, `ompt_scope_begin`, `ompt_scope_beginend`, `ompt_scope_end`, `ompt_scope_endpoint_t`, `ompt_scope_endpoint_t_values`, `ompt_target`, `ompt_target_data_alloc`, `ompt_target_data_alloc_async`
- Local functions: `static void on_ompt_callback_device_finalize(int device_num) {`

## Control Flow
The header supplies callback functions that print normalized OMPT event records. Including tests register these callbacks, execute target API or offload operations, and FileCheck matches the printed event sequence.

## Dependencies
- Header dependencies come from `#include <assert.h>`, `#include <stdio.h>`, `#include <stdlib.h>`, `#include <omp-tools.h>`.
- OMPT tests depend on `omp-tools.h`, the callback-printing helper, and the selected registration header.

## Integration Points
Integrates libomptarget operations with the OMPT tooling interface. Registration headers select which callback ABI is active, while test sources use target API calls or kernels to force callback delivery.

## Risks
- Callback ordering and availability can vary with EMI versus non-EMI registration and with whether device initialization is allowed.
- Asynchronous execution can hide ordering bugs unless synchronization and dependency edges are preserved exactly.

## Test/Build Signals
- No standalone RUN line; this file is a helper/header consumed by other lit tests.
- Pass/fail is also driven by runtime `assert` checks in the source.
