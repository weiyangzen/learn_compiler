# Research: sources/uclibc-ng/libc/sysdeps/linux/powerpc/bits/atomic.h

## Purpose
Provides architecture-specific atomic operation types, compare-and-exchange primitives, memory barriers, and compiler builtin hooks used by libc synchronization code. This file is a powerpc atomic component; its externally visible details are the constants, layouts, symbols, and calling-convention rules listed below.

## Important APIs/Data Structures
Detected preprocessor definitions: `__arch_compare_and_exchange_bool_32_acq`, `__arch_compare_and_exchange_bool_32_rel`, `__arch_compare_and_exchange_bool_64_acq`, `__arch_compare_and_exchange_val_64_acq`, `__arch_compare_and_exchange_bool_64_rel`, `__arch_compare_and_exchange_val_64_rel`, `__arch_atomic_exchange_64_acq`, `__arch_atomic_exchange_64_rel`, `__arch_atomic_exchange_and_add_64`, `__arch_atomic_increment_val_64`, `__arch_atomic_decrement_val_64`, `__arch_atomic_decrement_if_positive_64`, `atomic_read_barrier`, `__ARCH_REL_INSTR`, `__arch_compare_and_exchange_bool_8_acq`, `__arch_compare_and_exchange_bool_16_acq`, `__arch_compare_and_exchange_bool_8_rel`, `__arch_compare_and_exchange_bool_16_rel`, `plus 23 more. Direct includes: stdint.h`.

## Control Flow
Callers expand macros inline. Compare/exchange paths load the current value, compare it with the expected value, attempt the conditional store or builtin CAS, then apply acquire/release barriers as encoded by the macro.

## Dependencies
This file depends on direct includes listed above, feature-test and architecture configuration macros. Within the restricted source set, the closest peer dependencies are files from the same `powerpc` sysdeps directory and matching `bits/` or `sys/` ABI headers.

## Integration Points
Included by generic libc atomic and locking code; its typedefs and macros must match expectations from shared pthread, malloc, stdio, and dynamic-loader synchronization paths.

## Risks
PowerPC risks are dominated by register-save offsets, condition register and link register handling, endianness variants, kernel syscall conventions, and FPU/e500 feature conditionals.

## Test/Build Signals
Build an powerpc uClibc-ng configuration that includes this path and treats assembler warnings as failures where applicable.
