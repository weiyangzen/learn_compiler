# Research: sources/llvm-project/offload/test/offloading/strided_update/strided_update_struct_from.c

## Purpose
This file is a lit regression test for strided `target update` transfers for struct member arrays, focused on device-to-host `from` semantics. Local source comments describe the scenario as: This test checks that "update from" with user-defined mapper supports strided sections using fixed-size arrays in structs.

## Important APIs and Data Structures
- Includes: `#include <omp.h>`, `#include <stdio.h>`, `#include <stdlib.h>`
- Key directives: `declare mapper(custom : T v) map(to : v, v.len, v.data[0 : v.len])`; `target data map(mapper(custom), to : s)`; `target map(mapper(custom), tofrom : s)`; `target update from(s.data[0 : 8 : 2])`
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
- FileCheck/output signals include `CHECK: original host array values:`; `CHECK-NEXT: 0.000000`; `CHECK-NEXT: 1.000000`; `CHECK-NEXT: 2.000000`; `CHECK-NEXT: 3.000000` plus 17 additional check lines.
