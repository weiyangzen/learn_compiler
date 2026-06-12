# Research: sources/llvm-project/offload/test/offloading/std_complex_arithmetic.cpp

## Purpose
This file is a lit regression test for device support for `std::complex` arithmetic in target code. Local source comments describe the scenario as: FIXME: This fails to link due to missing math symbols. We should provide the needed math functions in the GPU `libm` and require the GPU C library.

## Important APIs and Data Structures
- Includes: `#include <cassert>`, `#include <complex>`, `#include <iostream>`
- Key directives: `target map(from : a_check)`; `target map(from : c)`
- Data/type declarations: `template <typename T> void test_map() {`; `template <typename RT, typename AT, typename BT> void test_plus(AT a, BT b) {`; `template <typename RT, typename AT, typename BT> void test_minus(AT a, BT b) {`; `template <typename RT, typename AT, typename BT> void test_mul(AT a, BT b) {`; `template <typename RT, typename AT, typename BT> void test_div(AT a, BT b) {`; `template <typename T> void test_complex() {`
- Local functions: `template <typename T> void test_map() {`; `template <typename RT, typename AT, typename BT> void test_plus(AT a, BT b) {`; `template <typename RT, typename AT, typename BT> void test_minus(AT a, BT b) {`; `template <typename RT, typename AT, typename BT> void test_mul(AT a, BT b) {`; `template <typename RT, typename AT, typename BT> void test_div(AT a, BT b) {`; `template <typename T> void test_complex() {`; `int main() {`

## Control Flow
The entry point initializes small scalar or array inputs, executes the OpenMP offload/directive sequence (target map(from : a_check), target map(from : c), target map(from : c), target map(from : c)), then validates host-visible output through assertions, `printf` lines, or FileCheck expectations.

## Dependencies
- LLVM lit offload substitutions: `%libomptarget-compilexx-generic`, `%libomptarget-run-generic`.
- Header dependencies come from `#include <cassert>`, `#include <complex>`, `#include <iostream>`.

## Integration Points
Integrates a focused OpenMP language construct with Clang offload compilation, libomptarget mapping/launch behavior, target plugin execution, and LLVM lit/FileCheck validation.

## Risks
- Target-specific gates in the RUN metadata indicate known backend limitations or expected failures.

## Test/Build Signals
- RUN pipeline: `%libomptarget-compilexx-generic && %libomptarget-run-generic` | `%libomptarget-compilexx-generic -O3 && %libomptarget-run-generic` | `%libomptarget-compilexx-generic -O3 -ffast-math && \` | `%libomptarget-run-generic`.
- Unsupported configurations: `amdgcn-amd-amdhsa`, `nvptx64-nvidia-cuda-LTO`, `intelgpu`.
- Pass/fail is also driven by runtime `assert` checks in the source.
