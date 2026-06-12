# Research: sources/uclibc-ng/libc/sysdeps/linux/mips/bits/atomic.h

## Purpose

This header provides mips atomic operation macros and inline helpers used by uClibc internals.

## Important APIs and Data Structures

Macros: `_MIPS_BITS_ATOMIC_H`, `MIPS_PUSH_MIPS2`, `MIPS_SYNC`, `R10K_BEQZ_INSN`, `MIPS_SYNC_STR_2`, `MIPS_SYNC_STR_1`, `MIPS_SYNC_STR`, `__arch_compare_and_exchange_xxx_8_int`, `__arch_compare_and_exchange_xxx_16_int`, `__arch_compare_and_exchange_xxx_32_int`, `__arch_compare_and_exchange_xxx_64_int`, `__arch_compare_and_exchange_bool_8_int`, `__arch_compare_and_exchange_bool_16_int`, `__arch_compare_and_exchange_bool_32_int`, `__arch_compare_and_exchange_bool_64_int`, `__arch_compare_and_exchange_val_8_int`, `__arch_compare_and_exchange_val_16_int`, `__arch_compare_and_exchange_val_32_int; additional symbols are present in the file.; typedefs: atomic32_t`, `uatomic32_t`, `atomic_fast32_t`, `uatomic_fast32_t`, `atomic64_t`, `uatomic64_t`, `atomic_fast64_t`, `uatomic_fast64_t`, `atomicptr_t`, `uatomicptr_t`, `atomic_max_t`, `uatomic_max_t`.; structs: none declared; function declarations: none declared

## Control Flow

Callers expand the macros inline; operations typically use architecture atomic instructions, barriers, or fallback loops to update memory and return prior/new values.

## Dependencies

It depends on compiler inline assembly support, MIPS ISA atomic primitives, and memory-ordering assumptions used by uClibc locks.

## Integration Points

It integrates low-level locking, pthread code, and libc internal reference/counting paths with architecture atomics.

## Risks

Incorrect barriers or constraints can create data races that only appear under concurrency. ISA availability must match the configured target CPU.

## Test/Build Signals

Build signals are compilation of threaded libc code. Runtime signals are stress tests for locks, compare/exchange, and test-and-set behavior.
