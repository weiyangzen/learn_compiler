# Research: sources/newlib-cygwin/config/asmcfi.m4

## Purpose
`config/asmcfi.m4` detects whether the assembler accepts `.cfi_*` pseudo-ops used for call frame information in assembly output.

## Important APIs/data structures
It defines one macro, `GCC_AS_CFI_PSEUDO_OP`. The cache variable is `gcc_cv_as_cfi_pseudo_op`, and the generated configuration define is `HAVE_AS_CFI_PSEUDO_OP`.

## Control flow
The macro uses `AC_CACHE_CHECK` around an `AC_TRY_COMPILE` test containing inline assembly with `.cfi_startproc` and `.cfi_endproc`. A successful compile sets the cache to `yes` and defines the feature macro.

## Dependencies
It depends on Autoconf compile tests, a working compiler path, and the assembler behind that compiler. The comment notes that the probe was borrowed from libffi.

## Integration points
Consumers include low-level runtime or library code that conditionally emits assembler CFI directives for unwinding and debugging support.

## Risks
The probe only checks that a minimal pair of directives compiles, not that all CFI directives used elsewhere are supported or semantically correct. Cross builds rely on compile-only behavior.

## Test/build signals
Configure should report `assembler .cfi pseudo-op support` as yes or no. A yes result should place `#define HAVE_AS_CFI_PSEUDO_OP 1` in generated config headers.
