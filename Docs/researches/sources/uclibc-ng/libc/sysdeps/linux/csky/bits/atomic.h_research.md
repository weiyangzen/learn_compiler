# Research: sources/uclibc-ng/libc/sysdeps/linux/csky/bits/atomic.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/csky/bits/atomic.h` is a CSKY uClibc header for atomic primitive types and compare/exchange hooks. It publishes constants, types, prototypes, or architecture feature macros that other libc files include to match the kernel/user ABI.

## Important APIs and Data Structures

Data declarations cover typedefs `atomic8_t`, `uatomic8_t`, `atomic_fast8_t`, `uatomic_fast8_t`, `atomic16_t`, `uatomic16_t`, `atomic_fast16_t`, `uatomic_fast16_t`.

Important macros/constants include `atomic_compare_and_exchange_bool_acq`, `atomic_compare_and_exchange_val_acq`.

## Control Flow

There is no runtime control flow. Preprocessor guards select declarations and constants for the active architecture/configuration, and including translation units consume those definitions during compilation.

## Dependencies

Includes used by this file are `stdint.h`, `sysdep.h`.

As a CSKY sysdeps file, it depends on the CSKY register ABI, compiler predefined macros, and adjacent CSKY bits headers.

## Integration Points

This header is included by CSKY libc source or by installed user-facing headers, so its definitions must stay ABI-compatible with the Linux kernel and uClibc public headers.

## Risks

Header drift from the kernel ABI or from uClibc feature macros can break source compatibility or produce wrong structure sizes for applications.

Architecture-local constants must stay consistent with the compiler ABI and the Linux kernel port for that architecture.

## Test and Build Signals

Cross-build the CSKY uClibc port and verify compiler/assembler acceptance of the port-specific headers or assembly.

Compile smoke tests that include the header with representative feature macros and check structure sizes/constants against kernel headers.
