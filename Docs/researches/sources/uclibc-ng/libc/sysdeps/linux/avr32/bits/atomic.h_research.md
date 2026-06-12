# Research: sources/uclibc-ng/libc/sysdeps/linux/avr32/bits/atomic.h

## Purpose
Defines avr32 private libc `<bits/...>` ABI constants, types, or inline helpers for `atomic`, matching Linux kernel and compiler expectations for this architecture.

## Important APIs / Data Structures
Key macros/constants: `_AVR32_BITS_ATOMIC_H`, `__arch_compare_and_exchange_val_8_acq`, `__arch_compare_and_exchange_val_16_acq`, `__arch_compare_and_exchange_val_32_acq`, `__arch_compare_and_exchange_val_64_acq`, `__arch_exchange_32_acq`, `__arch_atomic_exchange_and_add_32`, `__arch_atomic_decrement_if_positive_32`, `atomic_exchange_acq`, `atomic_exchange_and_add`, `atomic_decrement_if_positive`.

## Control Flow
There is no runtime branch flow; preprocessing selects constants and type layouts, and consumers compile those definitions into syscall wrappers, debuggers, signal code, or application-visible ABI structures.

## Dependencies
Includes: `inttypes.h`.

## Integration Points
Included indirectly by public libc headers such as `<fcntl.h>`, `<sys/syscall.h>`, `<setjmp.h>`, or other architecture wrappers; applications usually consume it through those public headers.

## Risks
Header constants and structure padding are ABI contracts; changing them can break binary compatibility even if C compilation still succeeds.

## Test / Build Signals
Build signal: compile or assemble this file as part of a uClibc-ng `avr32` target build. Header signal: preprocess representative consumers and compare emitted structure sizes, offsets, and constants against the kernel ABI for the target. No source-local test harness is present in the listed file.
