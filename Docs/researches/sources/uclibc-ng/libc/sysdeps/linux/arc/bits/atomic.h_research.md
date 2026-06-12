# Research: sources/uclibc-ng/libc/sysdeps/linux/arc/bits/atomic.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/arc/bits/atomic.h` defines architecture atomic operation primitives for the uClibc-ng arc Linux ABI. It is included indirectly by public libc headers or internal architecture code so C and assembly consumers see the target-specific layout and constants.

## Important APIs/Data Structures

- Includes: `<stdint.h>`, `<sysdep.h>`.
- Defines macros/constants such as `atomic_full_barrier`, `ARC_BARRIER_INSTR`, `__arch_compare_and_exchange_val_8_acq`, `__arch_compare_and_exchange_val_16_acq`, `__arch_compare_and_exchange_val_64_acq`, `__arch_compare_and_exchange_val_32_acq`, `USE_ATOMIC_COMPILER_BUILTINS`, `__arch_compare_and_exchange_val_8_rel`, `__arch_compare_and_exchange_val_16_rel`, `__arch_compare_and_exchange_val_64_rel`, `__arch_compare_and_exchange_val_32_rel`, `atomic_compare_and_exchange_val_acq`, `atomic_compare_and_exchange_val_rel`, `atomic_compare_and_exchange_bool_rel`, `__arch_exchange_32_acq`, `__arch_exchange_32_rel`.
- Exposes typedefs such as `atomic8_t`, `uatomic8_t`, `atomic_fast8_t`, `uatomic_fast8_t`, `atomic32_t`, `uatomic32_t`, `atomic_fast32_t`, `uatomic_fast32_t`, `atomicptr_t`, `uatomicptr_t`, `atomic_max_t`, `uatomic_max_t`.
- Uses Linux syscall identifiers/wrappers for `arc_usr_cmpxchg`.

## Control Flow

There is no runtime control flow; inclusion order and preprocessor branches define the observable behavior. Conditional paths include `#ifdef __A7__`, `#ifdef __CONFIG_ARC_HAS_ATOMICS__`, `#ifdef __A7__`, `#ifndef __NR_arc_usr_cmpxchg`, which select namespace exposure, feature availability, ABI variants, or compiler-specific definitions.

## Dependencies

This file depends on preprocessor includes `<stdint.h>`, `<sysdep.h>; Linux syscall numbers/wrappers for arc_usr_cmpxchg`; the public uClibc header that includes this bits/sys header, plus Linux kernel ABI compatibility.

## Integration Points

It integrates through the corresponding public libc header, which includes this bits header after setting namespace and feature-test macros. Applications see the resulting ABI through standard headers rather than including this file directly.

## Risks

- ABI drift is the main risk: field order, padding, constant values, or feature-test exposure must remain compatible with the Linux kernel and existing binaries for this architecture.

## Test/Build Signals

- Cross-build uClibc for `arc` and ensure this file is compiled or installed only for the intended architecture path.
- Compile smoke tests should include the owning public header, not this bits header directly, with relevant feature-test macros enabled and disabled.
