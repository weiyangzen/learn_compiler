# Research: sources/llvm-project/offload/test/offloading/strided_update/strided_update_multiple_arrays_count_expression.c

## Purpose
This file is a lit regression test for strided updates over multiple arrays in one directive using nontrivial count expressions in array-section syntax. Local source comments describe the scenario as: This test checks "update from" and "update to" with multiple arrays and variable count expressions. Tests both: (1) multiple arrays in single update clause with different count expressions, and (2) overlapping updates to the

## Important APIs and Data Structures
- Includes: `#include <omp.h>`, `#include <stdio.h>`
- Key directives: `target map(tofrom : n1, n2, arr1[0 : n1], arr2[0 : n2])`; `target data map(to : n1, n2, arr1[0 : n1], arr2[0 : n2])`; `target`; `target update from(arr1[0 : n1 / 2 : 2], arr2[0 : n2 / 5 : 2])`; `target data map(tofrom : n1, n2, arr1[0 : n1], arr2[0 : n2])`; `target update to(arr1[0 : n1 / 2 : 2], arr2[0 : n2 / 5 : 2])`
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
- FileCheck/output signals include `CHECK: Test 1: Update FROM - Multiple arrays`; `CHECK: from target arr1 results:`; `CHECK-NEXT: 0.000000`; `CHECK-NEXT: 1.000000`; `CHECK-NEXT: 4.000000` plus 23 additional check lines.
