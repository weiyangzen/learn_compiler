# Research: sources/llvm-project/offload/test/offloading/ompx_bare_shfl_down_sync.cpp

## Purpose
This file is a lit regression test for `ompx_bare` shuffle-down synchronization behavior.

## Important APIs and Data Structures
- Includes: `#include <cassert>`, `#include <cmath>`, `#include <cstdint>`, `#include <cstdio>`, `#include <limits>`, `#include <ompx.h>`, `#include <type_traits>`
- Key directives: `begin declare variant match(device = {arch(amdgcn)})`; `end declare variant`; `begin declare variant match(device = {arch(nvptx64)})`; `begin declare variant match(device = {kind(cpu)})`; `target teams ompx_bare num_teams(num_blocks) thread_limit(block_size) \`
- Data/type declarations: `template <typename T, std::enable_if_t<std::is_integral<T>::value, bool> = true>`; `template <typename T,`; `template <typename T> void test() {`
- Local functions: `bool equal(T LHS, T RHS) {`; `bool equal(T LHS, T RHS) {`; `template <typename T> void test() {`; `int main(int argc, char *argv[]) {`

## Control Flow
The entry point initializes small scalar or array inputs, executes the OpenMP offload/directive sequence (begin declare variant match(device = {arch(amdgcn)}), end declare variant, begin declare variant match(device = {arch(nvptx64)}), end declare variant), then validates host-visible output through assertions, `printf` lines, or FileCheck expectations.

## Dependencies
- LLVM lit offload substitutions: `%libomptarget-compilexx-run-and-check-generic`.
- Header dependencies come from `#include <cassert>`, `#include <cmath>`, `#include <cstdint>`, `#include <cstdio>`, `#include <limits>`, `#include <ompx.h>`, `#include <type_traits>`.
- The test is gated to GPU-capable configurations.

## Integration Points
Integrates Clang OpenMP extension lowering for `ompx` constructs with device runtime coordinate, ballot, shuffle, and bare-kernel support.

## Risks
- Target-specific gates in the RUN metadata indicate known backend limitations or expected failures.

## Test/Build Signals
- RUN pipeline: `%libomptarget-compilexx-run-and-check-generic`.
- Required features: `gpu`.
- Expected-failure metadata: `intelgpu`.
- FileCheck/output signals include `CHECK: PASS`.
