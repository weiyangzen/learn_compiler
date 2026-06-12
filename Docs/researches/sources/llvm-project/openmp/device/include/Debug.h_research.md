# Research: sources/llvm-project/openmp/device/include/Debug.h

## Purpose
This header provides assertion and unreachable utilities for the OpenMP device runtime.

## Important APIs/Data Structures
It declares C ABI helpers `__assert_assume`, `__assert_fail`, and `__assert_fail_internal`. The `ASSERT(expr, msg)` macro either reports and traps when assertion debug mode is enabled or emits an optimizer assumption. `UNREACHABLE(msg)` prints, traps, and marks code unreachable.

## Control Flow
`ASSERT` branches on `config::isDebugMode(DeviceDebugKind::Assertion)` at runtime. If disabled, it still forwards the expression to `__assert_assume` to help optimization.

## Dependencies
It includes `Configuration.h` and `LibC.h`, using debug configuration and `printf`.

## Integration Points
Used throughout device runtime code to enforce invariants while keeping optimized builds lean. `Debug.cpp` provides the C ABI implementation.

## Risks
When debug assertions are disabled, false assumptions can introduce undefined behavior if an invariant is violated. `UNREACHABLE` always prints/traps, so it requires a functioning `printf` path for diagnostics.

## Test/Build Signals
Build validates macro expansion in device code. Runtime assertion output and traps are visible only when the relevant debug kind is enabled.
