# Research: sources/valgrind/memcheck/tests/x86/pcmpgt.cpp

## Purpose
This C++ test validates Memcheck definedness propagation for signed SIMD greater-than compares (`pcmpgtb`, `pcmpgtw`, `pcmpgtd`, and, on amd64 mode, `pcmpgtq`).

## Important APIs and Data Structures
`union V128` exposes the same 128-bit storage as 64-, 32-, 16-, and 8-bit lanes. Template specializations of `cmpGT<T>` run the corresponding SIMD compare with inline assembly. `string_to_vbits` converts hex strings with `x` nibbles into data plus Valgrind V bits via `VALGRIND_SET_VBITS`. `doit<T,lane>` compares the actual undefinedness result with an expected boolean.

## Control Flow
`main` requires one argument, `amd64` or `x86`. It runs many lane-specific comparison cases, checking fully undefined, fully defined, sign-determined, and low-nibble ambiguous inputs. 64-bit lane tests run only for `amd64`; 32-, 16-, and 8-bit lane tests run for both modes.

## Dependencies
It depends on C++ templates, SIMD intrinsics headers for target feature declarations, inline x86/SSE assembly, and Memcheck client requests for setting and checking V bits.

## Integration Points
The x86 Makefile builds `pcmpgt.cpp` as `pcmpgt`; its `.vgtest` supplies the architecture argument and compares stderr against expected undefinedness reports.

## Risks
The test is very sensitive to target ISA support and architecture mode. The use of type-punned pointer casts and inline assembly requires compiler behavior compatible with the existing flags.

## Test/Build Signals
Passing behavior prints per-case lines where observed undefinedness matches expected undefinedness; mismatches are prefixed with `ERROR:`. Expected Memcheck diagnostics appear for cases labeled as undefined.
