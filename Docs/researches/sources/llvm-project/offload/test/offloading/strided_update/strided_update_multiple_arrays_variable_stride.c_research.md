# Research: sources/llvm-project/offload/test/offloading/strided_update/strided_update_multiple_arrays_variable_stride.c

## Purpose
This file is a lit regression test for strided updates over multiple arrays in one directive using runtime stride variables. Local source comments describe the scenario as: Tests multiple arrays with different variable strides in single update Initialize data on host

## Important APIs and Data Structures
- Includes: `#include <omp.h>`, `#include <stdio.h>`
- Key directives: `target data map(to : stride1, stride2, data1[0 : 10], data2[0 : 10])`; `target`; `target update from(data1[0 : 5 : stride1], data2[0 : 5 : stride2])`; `target data map(tofrom : stride1, stride2, data1[0 : 10], \`; `target update to(data1[0 : 5 : stride1], data2[0 : 5 : stride2])`
- Local functions: `void test_1_update_from_multiple() {`; `void test_2_update_to_multiple() {`; `int main() {`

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
- FileCheck/output signals include `CHECK: Test 1: Update FROM - Multiple arrays`; `CHECK: from target data1:`; `CHECK-NEXT: 0.000000`; `CHECK-NEXT: 1.000000`; `CHECK-NEXT: 4.000000` plus 23 additional check lines.
