# Research: sources/uclibc-ng/libc/sysdeps/linux/arm/bits/atomic.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/arm/bits/atomic.h` defines architecture atomic operation primitives for the uClibc-ng arm Linux ABI. It is included indirectly by public libc headers or internal architecture code so C and assembly consumers see the target-specific layout and constants.

## Important APIs/Data Structures

- Includes: `<stdint.h>`, `<sysdep.h>`.
- Defines macros/constants such as `atomic_full_barrier`, `__arch_compare_and_exchange_val_8_acq`, `__arch_compare_and_exchange_val_16_acq`, `__arch_compare_and_exchange_val_32_acq`, `__arch_compare_and_exchange_val_64_acq`.
- Exposes typedefs such as `atomic8_t`, `uatomic8_t`, `atomic_fast8_t`, `uatomic_fast8_t`, `atomic32_t`, `uatomic32_t`, `atomic_fast32_t`, `uatomic_fast32_t`, `atomicptr_t`, `uatomicptr_t`, `atomic_max_t`, `uatomic_max_t`.

## Control Flow

There is no runtime control flow; inclusion order and preprocessor branches define the observable behavior. Conditional paths include `#if defined __thumb__ && !defined __thumb2__`, `#ifdef __GCC_HAVE_SYNC_COMPARE_AND_SWAP_4`, `#elif defined __thumb2__`, `#ifdef __GCC_HAVE_SYNC_COMPARE_AND_SWAP_4`, `#elif defined __thumb2__`, which select namespace exposure, feature availability, ABI variants, or compiler-specific definitions.

## Dependencies

This file depends on preprocessor includes `<stdint.h>`, `<sysdep.h>`; the public uClibc header that includes this bits/sys header, plus Linux kernel ABI compatibility.

## Integration Points

It integrates through the corresponding public libc header, which includes this bits header after setting namespace and feature-test macros. Applications see the resulting ABI through standard headers rather than including this file directly.

## Risks

- ABI drift is the main risk: field order, padding, constant values, or feature-test exposure must remain compatible with the Linux kernel and existing binaries for this architecture.

## Test/Build Signals

- Cross-build uClibc for `arm` and ensure this file is compiled or installed only for the intended architecture path.
- Compile smoke tests should include the owning public header, not this bits header directly, with relevant feature-test macros enabled and disabled.
