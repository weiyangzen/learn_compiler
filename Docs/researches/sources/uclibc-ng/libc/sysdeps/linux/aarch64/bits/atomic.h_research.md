# Research: sources/uclibc-ng/libc/sysdeps/linux/aarch64/bits/atomic.h

## Purpose
defines target-specific atomic operation primitives used by libc internals and public headers.

## Important APIs/Data Structures
- Key macros/constants defined here include: `_AARCH64_ATOMIC_MACHINE_H`, `typeof`, `__HAVE_64B_ATOMICS`, `USE_ATOMIC_COMPILER_BUILTINS`, `__arch_compare_and_exchange_bool_8_int(mem`, `newval`, `oldval`, `model)`, `__arch_compare_and_exchange_bool_16_int(mem`, `newval`, `oldval`, `model)`, `__arch_compare_and_exchange_bool_32_int(mem`, `newval`, `oldval`, `model)`, `__arch_compare_and_exchange_bool_64_int(mem`, `newval`, `oldval`, `model)`, `__arch_compare_and_exchange_val_8_int(mem`, `newval`, `oldval`, `model)`, `__arch_compare_and_exchange_val_16_int(mem`, `newval`, `oldval`, `model)`, `__arch_compare_and_exchange_val_32_int(mem`, `newval`, `oldval`, `model)`, `__arch_compare_and_exchange_val_64_int(mem`, `newval`, `oldval`, `model)`, `atomic_compare_and_exchange_bool_acq(mem`, `new`, `old)`, `atomic_compare_and_exchange_val_acq(mem`, `new`, `old)`, `atomic_compare_and_exchange_val_rel(mem`, `new`, `old)`, `__arch_exchange_8_int(mem`, `newval`, `model)`, `__arch_exchange_16_int(mem`, `newval`, `model)`, `__arch_exchange_32_int(mem`, `newval`, `model)`.
- Direct include/build inputs visible in the file: `stdint.h`, `sysdep.h`.

## Control Flow
- is mostly preprocessor-driven: consumers include it to obtain constants, structure layouts, or feature switches selected for this architecture
- Consumers do not execute this file directly; compile-time conditionals choose the definitions that downstream C and assembly code sees.

## Dependencies
- Direct includes or make includes: `stdint.h`, `sysdep.h`.
- Local code calls or references helper APIs such as `__arch_compare_and_exchange_bool_8_int`, `__atomic_compare_exchange_n`, `__arch_compare_and_exchange_bool_16_int`, `__arch_compare_and_exchange_bool_32_int`, `__arch_compare_and_exchange_bool_64_int`, `__arch_compare_and_exchange_val_8_int`, `__arch_compare_and_exchange_val_16_int`, `__arch_compare_and_exchange_val_32_int`, `__arch_compare_and_exchange_val_64_int`, `atomic_compare_and_exchange_bool_acq`.

## Integration Points
- Feeds the Linux `aarch64` sysdeps layer, which supplies ABI constants, startup code, syscall glue, or register-layout definitions to the rest of libc.

## Risks
- Header constants and structure layouts are ABI: changing values or field order can break already-built applications and syscall translation.
- Preprocessor guards and feature-condition branches must match kernel and uClibc-ng configuration expectations across all supported build modes.

## Test/Build Signals
- Build signal: include the header through the public libc header path in a target build and verify no duplicate or missing definitions appear.
- Test signal: compile small ABI probes that validate constant values, structure sizes, and offsets against the target kernel headers expected by this tree.

