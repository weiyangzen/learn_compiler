# Research: sources/newlib-cygwin/include/opcode/arm.h

## Purpose

`arm.h` defines ARM architecture, coprocessor, FPU, SIMD, crypto, CRC, and feature-set constants used to describe which instructions are available on a given ARM target. It is a feature model header rather than an opcode table header.

## Important APIs and Data Structures

- Core extension bits include architecture generations and extensions from `ARM_EXT_V1` through `ARM_EXT_VIRT`, including Thumb, Thumb-2, DSP, barrier, security, OS, divide, multiprocessing, and virtualization features.
- Coprocessor extension bits include `ARM_CEXT_XSCALE`, `ARM_CEXT_MAVERICK`, `ARM_CEXT_IWMMXT`, and `ARM_CEXT_IWMMXT2`.
- FPU and related feature bits include FPA, Maverick, VFP variants, NEON, D32, FP16, FMA, ARMv8 FP/NEON/crypto, and CRC.
- Architecture aggregate macros define named profiles such as `ARM_ARCH_V4T`, `ARM_ARCH_V5TE`, `ARM_ARCH_V6M`, `ARM_ARCH_V7A`, `ARM_ARCH_V7M`, `ARM_ARCH_V8A`, and profile combinations like `ARM_ARCH_V8A_SIMD` and `ARM_ARCH_V8A_CRYPTOV1`.
- `arm_feature_set` stores two words: `core` and `coproc`.
- Helper macros include `ARM_FEATURE`, `ARM_CPU_HAS_FEATURE`, `ARM_CPU_IS_ANY`, `ARM_MERGE_FEATURE_SETS`, and `ARM_CLEAR_FEATURE`.

## Control Flow

Target selection constructs an `arm_feature_set` from architecture and FPU macros. Opcode selection, assembler validation, and disassembler configuration then test features with `ARM_CPU_HAS_FEATURE`, combine defaults or command-line extensions with `ARM_MERGE_FEATURE_SETS`, and remove disabled features with `ARM_CLEAR_FEATURE`.

The aggregate macros encode ARM profile inheritance. For example, ARMv7-M and ARMv6-M explicitly remove non-M features, while ARMv8-A builds on ARMv7-A plus multiprocessing, security, divide, virtualization, and ARMv8 markers.

## Dependencies

The header is self-contained and uses only C preprocessor constants plus `unsigned long` fields. It depends on consumers interpreting feature sets consistently across opcode tables, CPU selection logic, and assembler/disassembler option parsing.

## Integration Points

This file feeds ARM opcode availability checks in assembler and disassembler code. It also bridges CPU architecture selection with FPU/NEON/crypto option selection by storing core and coprocessor-style features in the same `arm_feature_set`.

## Risks

Feature macros are dense bitfields, and some historical bits have changed meaning or profile-specific exclusions. Incorrect aggregate definitions can silently enable invalid instructions or reject legal ones. `ARM_CPU_HAS_FEATURE` tests for any overlapping core or coprocessor bit, so callers that need all requested features must account for that semantic separately.

## Test and Build Signals

Signals include successful compilation of all ARM opcode users, correct target feature sets for named architectures, correct exclusion of non-M features from M-profile targets, expected FPU/NEON/crypto implication behavior, and assembler acceptance/rejection tests for instructions gated by Thumb-2, divide, barrier, VFP, NEON, crypto, and CRC features.
