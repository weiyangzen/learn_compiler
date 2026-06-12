# Research: sources/uclibc-ng/libc/sysdeps/linux/riscv64/bits/atomic.h

## Purpose
Provides architecture-specific atomic operation types, compare-and-exchange primitives, memory barriers, and compiler builtin hooks used by libc synchronization code. This file is a riscv64 atomic component; its externally visible details are the constants, layouts, symbols, and calling-convention rules listed below.

## Important APIs/Data Structures
Detected preprocessor definitions: `_RISCV64_ATOMIC_MACHINE_H`, `typeof`, `__HAVE_64B_ATOMICS`, `USE_ATOMIC_COMPILER_BUILTINS`, `__arch_compare_and_exchange_bool_8_int`, `__arch_compare_and_exchange_bool_16_int`, `__arch_compare_and_exchange_bool_32_int`, `__arch_compare_and_exchange_bool_64_int`, `__arch_compare_and_exchange_val_8_int`, `__arch_compare_and_exchange_val_16_int`, `__arch_compare_and_exchange_val_32_int`, `__arch_compare_and_exchange_val_64_int`, `atomic_compare_and_exchange_bool_acq`, `atomic_compare_and_exchange_val_acq`, `atomic_compare_and_exchange_val_rel`, `__arch_exchange_8_int`, `__arch_exchange_16_int`, `__arch_exchange_32_int`, `plus 10 more. Direct includes: stdint.h`, `sysdep.h`.

## Control Flow
Callers expand macros inline. Compare/exchange paths load the current value, compare it with the expected value, attempt the conditional store or builtin CAS, then apply acquire/release barriers as encoded by the macro.

## Dependencies
This file depends on direct includes listed above, feature-test and architecture configuration macros. Within the restricted source set, the closest peer dependencies are files from the same `riscv64` sysdeps directory and matching `bits/` or `sys/` ABI headers.

## Integration Points
Included by generic libc atomic and locking code; its typedefs and macros must match expectations from shared pthread, malloc, stdio, and dynamic-loader synchronization paths.

## Risks
RISC-V 64-bit risks include LP64 register sizing, syscall error-range checks, atomic builtin availability, and keeping shared RISC-V headers synchronized with 64-bit ABI expectations.

## Test/Build Signals
Build an riscv64 uClibc-ng configuration that includes this path and treats assembler warnings as failures where applicable.
