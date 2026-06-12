# Research: sources/valgrind/none/tests/arm64/Makefile.am

## Purpose

`Makefile.am` defines the Automake integration for Valgrind's `none/tests/arm64` test directory. It lists distributed expected-output and `.vgtest` files, declares which test executables are built for `make check`, gates architecture-extension tests behind configure-time conditionals, and assigns per-program compiler/linker flags.

## Important APIs and Data Structures

- `include $(top_srcdir)/Makefile.tool-tests.am` imports shared Valgrind tool-test build rules.
- `dist_noinst_SCRIPTS` distributes local output filters: `filter_stderr` and `filter_nan`.
- `EXTRA_DIST` enumerates expected stdout files, `.vgtest` drivers, and alternate expected output such as `memory_test.stdout.exp-clang`.
- `check_PROGRAMS` lists executables built for the test suite, including unconditional programs such as `allexec`, `bug484426`, `bug489338`, `cvtf_imm`, `dc_cvax`, `fp_and_simd`, `integer`, `memory_test`, `fmadd_sub`, and `ldxp_stxp`.
- Conditional blocks add `crc32`, `atomics_v81`, `simd_v81`, `v8crypto`, `fp_and_simd_v82`, `sha512_v82`, C++ constexpr tests, and dot-product tests when configured features are available.
- Per-target variables set C/C++ standards, architecture flags, source lists, and `-lm` link requirements.

## Control Flow

Automake processes this file during build-system generation. The flow is declarative: shared rules are included, scripts and distributed files are named, base `check_PROGRAMS` are defined, conditional feature blocks append optional programs, global 64-bit flags are added to C/C++/assembler flags, and target-specific flags/sources/link libraries override or extend defaults.

There is no runtime control flow in this file. Its decisions happen at configure/build time through Automake conditionals such as `BUILD_ARMV8_CRC_TESTS`, `BUILD_ARMV81_TESTS`, `BUILD_ARMV8_CRYPTO_TESTS`, `BUILD_ARMV82_TESTS`, `HAVE_SHA3`, `HAVE_CONSTEXPR_IF`, and `BUILD_ARMV82_DOTPROD_TESTS`.

## Dependencies

The file depends on the top-level Valgrind Automake infrastructure and configure substitutions such as `@FLAG_M64@` and `@FLAG_W_NO_NONNULL@`. It assumes compiler support for target architecture switches like `-march=armv8-a+crc`, `-march=armv8.1-a`, `-march=armv8.2-a+fp16+crypto`, and `-march=armv8.2-a+sha3`. C++ tests require C++11 or C++17 support as declared.

## Integration Points

This is the primary build integration point for ARM64 `none` tests. It binds source files to executable names, binds executables to `.vgtest`/expected-output assets through distribution lists, and ensures extension-specific tests are only built when configured support exists. The multi-source tests `fp_and_simd`, `fp_and_simd_v82`, `sha512_v82`, and `v8crypto` share `simd.h` and `simd.c`.

## Risks

Missing a file from `EXTRA_DIST` can make release tarballs incomplete even if local builds pass. Incorrect conditionals can build unsupported architecture-extension code on incompatible compilers. Per-target `-march` flags are tightly coupled to instruction usage in the corresponding C files. Because expected outputs are distributed separately from executable declarations, adding or renaming a test requires coordinated updates in several lists.

## Test/Build Signals

Useful signals are successful `autoreconf`/Automake processing, `make check` building the unconditional programs with `@FLAG_M64@`, and optional programs appearing only when their feature conditionals are true. Link success for programs with `-lm` and C++ standard flags confirms the target-specific variables are being applied.
