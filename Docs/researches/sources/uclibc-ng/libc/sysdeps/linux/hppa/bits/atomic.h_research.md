# Research: sources/uclibc-ng/libc/sysdeps/linux/hppa/bits/atomic.h

## Purpose
Defines hppa-specific private libc header content for `atomic.h`, overriding generic uClibc-ng constants, types, or feature flags where Linux ABI details differ. The source is 99 lines / 3077 bytes and belongs to the HP PA-RISC Linux/uClibc-ng architecture port subset requested for group_007339.

## Important APIs/Data Structures
- Types and layouts: `atomic8_t`, `uatomic8_t`, `atomic_fast8_t`, `uatomic_fast8_t`, `atomic32_t`, `uatomic32_t`, `atomic_fast32_t`, `uatomic_fast32_t`, `atomicptr_t`, `uatomicptr_t`, `atomic_max_t`, `uatomic_max_t`.
- Important macros/constants: `ABORT_INSTRUCTION = __asm__("iitlbp %r0,(%sr0`, `%r0)")`, `EFAULT = 14`, `ENOSYS = 251`, `_BITS_ATOMIC_H = 1`, `LWS = "0xb0"`, `LWS_CAS = "0"`, `LWS_CLOBBER = "r1"`, `"r26"`, `"r25"`, `"r24"`, `"r23"`, `"r22"`, `"r21"`, `"r20"`, `"r28"`, `"r31"`, `"memory"`, `ASM_EAGAIN = "11"`, `atomic_compare_and_exchange_val_acq(mem`, `newval`, `oldval) = \`, `atomic_compare_and_exchange_bool_acq(mem`, `newval`, `oldval) = \`.

## Control Flow
There is no runtime control flow. The preprocessor includes this header from public libc headers or arch internals, exposes constants/types/macros, and conditionally selects definitions based on feature-test and architecture macros.

## Dependencies
- Includes: `<stdint.h>`, `<errno.h>`, `<bits/kernel-features.h>`.
- Depends on the hppa Linux kernel ABI, uClibc-ng sysdeps include ordering, and the target assembler/compiler accepting the architecture-specific syntax..
- Header consumers depend on this file matching the kernel UAPI structure sizes, constants, and feature-test expectations..

## Integration Points
- Included indirectly by public libc headers such as setjmp.h, sys/syscall.h, sys/stat.h, fcntl.h, or architecture feature headers.

## Risks
- ABI drift is the main risk: changing field order, type width, signal/context constants, or feature macros can silently break applications and kernel interaction.

## Test/Build Signals
- Build signal: compile or assemble this file as part of the uClibc-ng hppa sysdeps build with the target cross toolchain.
- Header signal: preprocess representative users of the corresponding public header and compare struct sizes/constants against kernel UAPI expectations.
