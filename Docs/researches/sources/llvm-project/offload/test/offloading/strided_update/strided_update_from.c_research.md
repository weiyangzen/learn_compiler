# Research: sources/llvm-project/offload/test/offloading/strided_update/strided_update_from.c

## Purpose
This file is a lit regression test for strided `target update` array-section transfers, focused on device-to-host `from` semantics. Local source comments describe the scenario as: This test checks that "update from" clause in OpenMP is supported when the elements are updated in a non-contiguous manner. This test checks that #pragma omp target update from(data[0:4:2]) correctly updates only every

## Important APIs and Data Structures
- Includes: `#include <omp.h>`, `#include <stdio.h>`
- Key directives: `// target update from(data[0:4:2]) correctly updates only every`; `target map(tofrom : len, data[0 : len])`; `target data map(to : len, data[0 : len])`; `target`; `target update from(data[0 : 4 : 2])`
- Local functions: `int main() {`

## Control Flow
`main` or small helper functions initialize host data, create device mappings with target data or enter-data directives, mutate either host or device values, execute one or more strided `target update` directives, then print or assert the elements that should have moved. The control path deliberately leaves non-selected stride positions unchanged so transfer granularity is observable.

## Dependencies
- LLVM lit offload substitutions: `%libomptarget-compile-run-and-check-generic`.
- Header dependencies come from `#include <omp.h>`, `#include <stdio.h>`.

## Integration Points
Integrates Clang parsing/lowering of strided OpenMP array sections with libomptarget mapping table updates and plugin data-transfer calls. The printed results are end-to-end evidence that front-end bounds, runtime sections, and device copies agree.

## Risks
- Off-by-one errors in lower bound, count, or stride calculation can silently transfer the wrong elements.
- Pointer and struct-member variants are sensitive to mapping identity and present-table lookup semantics.

## Test/Build Signals
- RUN pipeline: `%libomptarget-compile-run-and-check-generic`.
- FileCheck/output signals include `CHECK: 0.000000`; `CHECK: 1.000000`; `CHECK: 4.000000`; `CHECK: 3.000000`; `CHECK: 8.000000` plus 7 additional check lines.
