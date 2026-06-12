# Research: sources/llvm-project/offload/test/offloading/strided_update/strided_update_multiple_from.c

## Purpose
This file is a lit regression test for strided `target update` array-section transfers, focused on multiple device-to-host `from` clauses. Local source comments describe the scenario as: This test checks that #pragma omp target update from(data1[0:3:4], data2[0:2:5]) correctly updates disjoint strided sections of multiple arrays from the device to the host.

## Important APIs and Data Structures
- Includes: `#include <omp.h>`, `#include <stdio.h>`
- Key directives: `// This test checks that target update from(data1[0:3:4],`; `target map(tofrom : data1[0 : len], data2[0 : len])`; `target data map(to : data1[0 : len], data2[0 : len])`; `target`; `target update from(data1[0 : 3 : 4], data2[0 : 2 : 5])`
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
- FileCheck/output signals include `CHECK: data1: 0.0 1.0 2.0 3.0 4.0 5.0 6.0 7.0 8.0 9.0 10.0 11.0`; `CHECK: data2: 0.0 10.0 20.0 30.0 40.0 50.0 60.0 70.0 80.0 90.0 100.0 110.0`; `CHECK: data1: 0.0 1.0 2.0 3.0 8.0 5.0 6.0 7.0 16.0 9.0 10.0 11.0`; `CHECK: data2: 100.0 10.0 20.0 30.0 40.0 150.0 60.0 70.0 80.0 90.0 100.0`.
