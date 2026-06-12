# Research: sources/llvm-project/offload/test/offloading/strided_update/strided_update_struct_multiple_from.c

## Purpose
This file is a lit regression test for strided `target update` transfers for struct member arrays, focused on multiple device-to-host `from` clauses. Local source comments describe the scenario as: This test checks that #pragma omp target update from(s1.data[0:6:2], s2.data[0:4:3]) correctly updates strided sections covering the full arrays from device to host.

## Important APIs and Data Structures
- Includes: `#include <omp.h>`, `#include <stdio.h>`, `#include <stdlib.h>`
- Key directives: `// This test checks that target update from(s1.data[0:6:2],`; `target data map(to : s1, s2)`; `target map(tofrom : s1, s2)`; `target update from(s1.data[0 : 6 : 2], s2.data[0 : 4 : 3])`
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
- FileCheck/output signals include `CHECK: original host struct array values:`; `CHECK-NEXT: s1.data:`; `CHECK-NEXT: 0.0`; `CHECK-NEXT: 1.0`; `CHECK-NEXT: 2.0` plus 11 additional check lines.
