# Research: sources/llvm-project/mlir/test/Integration/Dialect/SparseTensor/CPU/lit.local.cfg

## Purpose
This lit config gates SparseTensor CPU integration tests on platform support and configures substitutions for optional ArmSVE vector-length-agnostic testing.

## Important APIs/Data Structures
It imports `sys` and `lit.llvm.llvm_config`, reads `config.mlir_run_arm_sve_tests`, and appends `%ENABLE_VLA` and `%VLA_ARCH_ATTR_OPTIONS` substitutions.

## Control Flow
The directory is unsupported on Windows. If ArmSVE tests are enabled, `%ENABLE_VLA` is set to `true` and `%VLA_ARCH_ATTR_OPTIONS` to `--march=aarch64 --mattr="+sve"`; otherwise they are set to `false` and an empty string.

## Dependencies
It depends on lit site flags for ArmSVE and on MLIR/LLVM runner support for the substituted architecture attributes.

## Integration Points
SparseTensor CPU RUN lines can use the substitutions to compile or skip vector-length-agnostic variants consistently.

## Risks
The file imports `llvm_config` but does not use it, which is harmless but could look stale. Incorrect ArmSVE feature detection changes generated command lines.

## Test/Build Signals
Lit substitutions reveal whether VLA paths are enabled and with which architecture attributes.
