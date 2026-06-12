# Research: sources/llvm-project/offload/test/offloading/strided_update/strided_update_struct_partial_to.c

## Purpose
This file is a lit regression test for strided `target update` transfers for struct member arrays, focused on partial host-to-device sections. Local source comments describe the scenario as: This test checks that #pragma omp target update to(s.data[0:2:3]) correctly updates every third element (stride 3) from the host to the device for struct member arrays.

## Important APIs and Data Structures
- Includes: `#include <omp.h>`, `#include <stdio.h>`, `#include <stdlib.h>`
- Key directives: `// This test checks that target update to(s.data[0:2:3]) correctly`; `target data map(tofrom : s)`; `target map(tofrom : s)`; `target update to(s.data[0 : 2 : 3])`
- Data/type declarations: `typedef struct {`
- Local functions: `int main() {`

## Control Flow
`main` or small helper functions initialize host data, create device mappings with target data or enter-data directives, mutate either host or device values, execute one or more strided `target update` directives, then print or assert the elements that should have moved. The control path deliberately leaves non-selected stride positions unchanged so transfer granularity is observable.

## Dependencies
- LLVM lit offload substitutions: `%libomptarget-compile-run-and-check-generic`.
- Header dependencies come from `#include <omp.h>`, `#include <stdio.h>`, `#include <stdlib.h>`.

## Integration Points
Integrates Clang parsing/lowering of strided OpenMP array sections with libomptarget mapping table updates and plugin data-transfer calls. The printed results are end-to-end evidence that front-end bounds, runtime sections, and device copies agree.

## Risks
- Off-by-one errors in lower bound, count, or stride calculation can silently transfer the wrong elements.
- Pointer and struct-member variants are sensitive to mapping identity and present-table lookup semantics.

## Test/Build Signals
- RUN pipeline: `%libomptarget-compile-run-and-check-generic`.
- FileCheck/output signals include `CHECK: original host struct array values:`; `CHECK-NEXT: 0.0`; `CHECK-NEXT: 1.0`; `CHECK-NEXT: 2.0`; `CHECK-NEXT: 3.0` plus 10 additional check lines.
