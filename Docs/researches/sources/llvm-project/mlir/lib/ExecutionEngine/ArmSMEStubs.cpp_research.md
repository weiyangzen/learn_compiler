# Research: sources/llvm-project/mlir/lib/ExecutionEngine/ArmSMEStubs.cpp

## Purpose
This file provides weak C ABI stubs for Arm SME ABI routines so current MLIR Arm SME tests can run without requiring compiler-rt's SME assembly implementation. The stubs are intentionally minimal and diagnostic.

## Important APIs/data structures
- `sme_state` is a two-field struct returned by `__arm_sme_state`.
- Exported weak symbols are `__arm_sme_state`, `__arm_tpidr2_restore`, `__arm_tpidr2_save`, and `__arm_za_disable`.
- `MLIR_ARMSMEABISTUBS_EXPORTED` controls platform-specific export/import and weak visibility.

## Control Flow
Each exported routine writes a warning to `stderr` indicating that the routine is stubbed. `__arm_sme_state` returns a zero-initialized `sme_state`; the other routines return void.

## Dependencies
The file depends on LLVM compiler attribute helpers, `<cstdint>`, and `<iostream>`. The real ABI routines are expected to come from compiler-rt when available.

## Integration Points
Execution-engine CMake builds `mlir_arm_sme_abi_stubs`. The stubs can be overridden through the `ARM_SME_ABI_ROUTINES_SHLIB` CMake cache variable or by stronger definitions from compiler-rt.

## Risks
The comments state this works only because current tests do not rely on nested ZA-enabled calls. Real SME state preservation semantics are not implemented. Any production-like use that depends on TPIDR2/ZA state correctness must use the real ABI routines.

## Test/build signals
Build coverage is the `mlir_arm_sme_abi_stubs` shared library. Test output may contain warnings from the stub calls. A stronger signal for correctness is replacing the stubs with compiler-rt routines and verifying SME tests still pass without warnings.
