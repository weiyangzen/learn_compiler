# Research: sources/llvm-project/offload/test/ompt/register_emi_map.h

## Purpose
This file is a lit regression test for OMPT tool-registration helper for the emi map callback configuration. Local source comments describe the scenario as: From openmp/runtime/test/ompt/callback.h OMPT entry point handles Init functions

## Important APIs and Data Structures
- Includes: `#include <omp-tools.h>`
- OpenMP/OMPT runtime symbols: `omp_version`, `ompt_callback_device_finalize`, `ompt_callback_device_initialize`, `ompt_callback_device_load`, `ompt_callback_t`, `ompt_callback_target_data_op_emi`, `ompt_callback_target_emi`, `ompt_callback_target_map_emi`, `ompt_callback_target_submit_emi`, `ompt_data_t`, `ompt_finalize`, `ompt_function_lookup_t`
- Local functions: `void ompt_finalize(ompt_data_t *tool_data) {}`
- Callback/helper macros: `#define register_ompt_callback_t(name, type)                                   \`; `#define register_ompt_callback(name) register_ompt_callback_t(name, name##_t)`

## Control Flow
The header defines an OMPT tool entry point, initializes callback lookup through the OMPT function table, registers the callback set selected by the filename, and returns the tool result expected by including tests. Runtime flow begins when libomp asks for the tool via `ompt_start_tool`.

## Dependencies
- Header dependencies come from `#include <omp-tools.h>`.
- OMPT tests depend on `omp-tools.h`, the callback-printing helper, and the selected registration header.

## Integration Points
Integrates libomptarget operations with the OMPT tooling interface. Registration headers select which callback ABI is active, while test sources use target API calls or kernels to force callback delivery.

## Risks
- Callback ordering and availability can vary with EMI versus non-EMI registration and with whether device initialization is allowed.

## Test/Build Signals
- No standalone RUN line; this file is a helper/header consumed by other lit tests.
- Pass/fail is primarily the process exit status and any lit-level command failure.
