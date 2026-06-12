# Research: sources/valgrind/none/tests/arm64/simd.h

## Purpose
Defines the ARM64 SIMD test harness types and code-generation macros used by multiple architecture-specific vector and crypto test programs.

## Important APIs/Data Structures
The header defines shared types/macros for consumers. Includes are `assert.h`, `stdio.h`, `string.h`; macros include `ARM64_SIMD_H`, `False`, `True`, `ITERS`, `DO50`, `GEN_UNARY_TEST`, `GEN_BINARY_TEST`, `GEN_SHIFT_TEST`, `GEN_ONEINT_ONEVEC_TEST`, `GEN_TWOVEC_TEST`, `GEN_THREEVEC_TEST`, `GEN_FOURVEC_TEST`; declared or inline helper names include `shortToSingle`, `randULong`, `showV128`, `showBlock`, `dup4x16`. Important structures are the `V128` union and scalar typedefs; important APIs are vector display helpers, duplication helpers, random generation hooks, and macro families such as `GEN_UNARY_TEST`, `GEN_BINARY_TEST`, and shift/element variants.

## Control Flow
There is no standalone runtime entry point. Control flow is introduced into including translation units through inline helpers and generated macros, so call order is owned by each test program that includes the header.

## Dependencies
Dependencies are the included headers (`assert.h`, `stdio.h`, `string.h`) plus compiler support for any macro extensions used by the harness.

## Integration Points
Integration points are source files in the same test directory that include the header to share checked syscall wrappers or SIMD test-generation machinery.

## Risks
Risks include macro side effects, compiler-extension dependence, duplicated typedefs, and accidental changes that affect many tests because this header is shared.

## Test/Build Signals
Build signals come from every dependent test compiling cleanly. Test signals are stable output from all programs using the header and absence of spurious fd-leak or SIMD result diffs.
