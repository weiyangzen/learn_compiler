# Research: sources/valgrind/tests/arm64_features.c

## Purpose
This probe determines whether the host ARM64 processor exposes named feature bits through auxiliary vector hardware capability words.

## Important APIs/Data Structures
Important data structures are `capability` entries mapping feature names to `HWCAP` bits, arrays for `hwcaps` and `hwcaps2`, and FreeBSD's local `getauxval` implementation over `Elf_Auxinfo`. Exit-code constants define present, absent, unrecognized, and usage-error outcomes.

## Control Flow
On ARM64 builds it obtains `AT_HWCAP` and `AT_HWCAP2`, finds the requested feature name, checks the corresponding bit, and exits with the feature status. On non-ARM64 builds the feature is unrecognized. FreeBSD first walks auxv manually via `environ`.

## Dependencies
Depends on `sys/auxv.h` when available, FreeBSD `elf.h` and `sys/exec.h`, and Valgrind architecture macros such as `VGA_arm64` and `VGO_freebsd`.

## Integration Points
Integrates with regression-test gating for ARM64 instruction tests, letting tests require features like SIMD, crypto, atomics, SVE, and related HWCAP2 features.

## Risks
Feature names and bit constants can lag kernel headers or architecture revisions. Some fallback `#define` values assume Linux bit assignments. FreeBSD auxv parsing depends on process environment layout.

## Test/Build Signals
A successful build on ARM64 and non-ARM64 platforms is required. Runtime signals are exit code 0 for available features, 1 for absent features, 2 for unknown names/non-ARM64, and 3 for bad usage.
