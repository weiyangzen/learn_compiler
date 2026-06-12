# Research: sources/valgrind/tests/x86_amd64_features.c

## Purpose
This probe reports whether the current x86 or AMD64 CPU and OS support selected instruction-set features.

## Important APIs/Data Structures
Important helpers are `cpuid`, `vendorStringEquals`, `have_xgetbv`, and `go`. It maps feature names to CPUID leaf/subleaf masks in EAX/EBX/ECX/EDX and has flags for AMD-only and OS-enabled AVX state checks.

## Control Flow
`main` validates one feature argument. On x86/AMD64 builds, `go` chooses CPUID masks for recognized names, checks vendor requirements, verifies the CPUID leaf exists, tests register bits, and for AVX uses `xgetbv` to confirm XMM/YMM state enablement. Non-x86 builds return unrecognized.

## Dependencies
Depends on GCC-style inline assembly, standard C headers, and Valgrind architecture macros `VGA_x86` and `VGA_amd64`.

## Integration Points
Used by x86/AMD64 regression tests to gate instruction tests for FPU, CMOV, MMX, SSE family, AVX, FMA4, F16C, RDRAND, RDSEED, and related features.

## Risks
Feature coverage is manual and can lag CPU evolution. Inline assembly assumes compiler/register conventions. AVX detection is AMD64-only through `xgetbv`, so 32-bit OS support is intentionally conservative.

## Test/Build Signals
Exit status follows the documented feature probe convention: 0 present, 1 absent, 2 unrecognized/non-x86, 3 usage error.
