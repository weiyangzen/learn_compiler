# Research: sources/llvm-project/offload/test/offloading/interop.c

## Purpose
This file is a lit regression test for OpenMP interop initialization, use, destroy, and dependency integration.

## Important APIs and Data Structures
- Includes: `#include <assert.h>`, `#include <omp.h>`, `#include <stdint.h>`, `#include <stdio.h>`, `#include <stdlib.h>`
- OpenMP/OMPT runtime symbols: `omp_get_default_device`, `omp_get_interop_int`, `omp_get_interop_name`, `omp_get_interop_ptr`, `omp_get_interop_str`, `omp_get_interop_type_desc`, `omp_interop_property_t`, `omp_interop_t`, `omp_ipr_first`, `omp_ipr_targetsync`
- Key directives: `parallel master`; `interop init(targetsync : interop) device(device_id) nowait`; `interop use(interop) depend(in : D0, D2)`; `interop destroy(interop) depend(in : D0, D2) device(device_id)`
- Data/type declarations: `typedef void *cudaStream_t;`
- Local functions: `int main() {`

## Control Flow
The program obtains a target device, initializes an OpenMP interop object, exercises use and destroy operations with dependency clauses where present, then checks either printed backend properties or successful completion.

## Dependencies
- LLVM lit offload substitutions: `%libomptarget-compile-run-and-check-generic`.
- Header dependencies come from `#include <assert.h>`, `#include <omp.h>`, `#include <stdint.h>`, `#include <stdio.h>`, `#include <stdlib.h>`.

## Integration Points
Integrates OpenMP interop directives with backend plugin handles and task dependency management.

## Risks
- Asynchronous execution can hide ordering bugs unless synchronization and dependency edges are preserved exactly.
- Target-specific gates in the RUN metadata indicate known backend limitations or expected failures.

## Test/Build Signals
- RUN pipeline: `%libomptarget-compile-run-and-check-generic`.
- Expected-failure metadata: `!intelgpu`.
- FileCheck/output signals include `CHECK: PASS`.
