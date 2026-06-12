# Research: sources/llvm-project/offload/test/offloading/strided_update/strided_update_count_expression.c

## Purpose
This file is a lit regression test for strided `target update` array-section transfers using nontrivial count expressions in array-section syntax. Local source comments describe the scenario as: This test checks that "update from" and "update to" clauses in OpenMP are supported when elements are updated in a non-contiguous manner with variable count expression. Tests #pragma omp target update from/to(data[0:len/2:2])

## Important APIs and Data Structures
- Includes: `#include <omp.h>`, `#include <stdio.h>`
- Key directives: `// count expression. Tests target update from/to(data[0:len/2:2])`; `target data map(to : len, data[0 : len])`; `target`; `target update from(data[0 : len / 2 : 2])`; `target data map(tofrom : len, data[0 : len])`; `target update to(data[0 : len / 2 : 2])`
- Local functions: `void test_1_update_from() {`; `void test_2_update_to() {`; `int main() {`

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
- FileCheck/output signals include `CHECK: Test 1: Update FROM device`; `CHECK: original host array values:`; `CHECK-NEXT: 0.000000`; `CHECK-NEXT: 1.000000`; `CHECK-NEXT: 2.000000` plus 14 additional check lines.
