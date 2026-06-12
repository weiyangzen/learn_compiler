# Research: sources/llvm-project/mlir/test/Integration/Dialect/LLVMIR/CPU/lit.local.cfg

## Purpose
This lit config configures `%lli` and native utility library substitution for LLVMIR CPU integration tests, including optional RISC-V vector emulation.

## Important APIs/Data Structures
It uses `config.riscv_emulator_lli_executable`, `config.riscv_emulator_utils_lib_dir`, `config.mlir_lib_dir`, `config.riscv_vector_emulator_executable`, `config.riscv_vector_emulator_options`, and `config.substitutions`.

## Control Flow
The file starts with `lli` as the default interpreter, substitutes a RISC-V emulator-specific `lli` if provided, appends `%mlir_native_utils_lib_dir`, and then either builds an emulation command wrapping `lli --march=riscv64 -mattr=+v` or uses the selected `lli` directly.

## Dependencies
It depends on lit site variables for RISC-V emulation and MLIR library paths.

## Integration Points
Tests in this directory use `%lli` and `%mlir_native_utils_lib_dir` in RUN lines to execute generated LLVM IR under native or emulated environments.

## Risks
Command construction is string-based and sensitive to spaces/options. Misconfigured emulator paths can make all dependent integration tests fail.

## Test/Build Signals
Successful lit expansion should provide `%lli` as either `lli`, an emulator-provided `lli`, or a qemu-style command with RISC-V vector attributes.
