# Research: sources/llvm-project/mlir/lib/ExecutionEngine/ArmRunnerUtils.cpp

## Purpose
This file provides C ABI helpers for configuring Arm SVE and SME vector lengths at runtime. It is intended for MLIR execution tests and runners that need to set vector length before executing generated Arm code.

## Important APIs/data structures
- `setArmVLBits(uint32_t bits)` sets non-streaming SVE vector length.
- `setArmSVLBits(uint32_t bits)` sets SME streaming vector length.
- `setArmVectorLength(helperName, option, bits)` validates and applies the setting.
- Local definitions for `PR_SVE_SET_VL`, `PR_SME_SET_VL`, and `PR_VL_LEN_MASK` allow compilation even when host headers lack newer constants.

## Control Flow
The exported functions call `setArmVectorLength` with the corresponding `prctl` option. On Linux AArch64, the helper validates that `bits` is a power of two between 128 and 2048, converts bits to bytes, masks the value, and calls `prctl`. Invalid inputs or failed `prctl` calls print an error and abort. On unsupported platforms, the helper prints that the function is unsupported and aborts.

## Dependencies
The file depends on LLVM `MathExtras` for power-of-two validation, `<sys/prctl.h>` on Linux, and standard I/O headers. Export visibility uses `__declspec(dllexport)` on Windows/Cygwin and default ELF visibility elsewhere.

## Integration Points
Execution-engine CMake builds this as `mlir_arm_runner_utils`. MLIR tests or generated code can dynamically link the shared library and call the exported helpers before running SVE/SME code.

## Risks
Changing vector length is ABI-sensitive; the comments warn against calling from functions that use SVE registers or inline callees that use them. Unsupported platforms and invalid values abort rather than returning errors, which is suitable for tests but harsh for embedding. The helper assumes Linux AArch64 `prctl` behavior.

## Test/build signals
Build signals are the `mlir_arm_runner_utils` shared library target. Tests should include valid and invalid vector lengths on Linux AArch64 or emulation, and should treat unsupported-host aborts as expected when run elsewhere.
