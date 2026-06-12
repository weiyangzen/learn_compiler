# Research: sources/uclibc-ng/libc/sysdeps/linux/arm/bits/shm.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/arm/bits/shm.h` defines System V shared-memory ABI structures and limits for the uClibc-ng arm Linux ABI. It is included indirectly by public libc headers or internal architecture code so C and assembly consumers see the target-specific layout and constants.

## Important APIs/Data Structures

- Includes: `<bits/types.h>`.
- Defines macros/constants such as `SHM_R`, `SHM_W`, `SHM_RDONLY`, `SHM_RND`, `SHM_REMAP`, `SHM_LOCK`, `SHM_UNLOCK`, `SHMLBA`, `SHM_STAT`, `SHM_INFO`, `SHM_DEST`, `SHM_LOCKED`, `SHM_HUGETLB`, `SHM_NORESERVE`.
- Declares data records including `shmid_ds`, `ipc_perm`, `shminfo`, `shm_info`.
- Exposes typedefs such as `shmatt_t`.
- References external entry points `__getpagesize`.

## Control Flow

There is no runtime control flow; inclusion order and preprocessor branches define the observable behavior. Conditional paths include `#ifndef _SYS_SHM_H`, `#if defined(__UCLIBC_USE_TIME64__)`, `#ifdef __USE_MISC`, which select namespace exposure, feature availability, ABI variants, or compiler-specific definitions.

## Dependencies

This file depends on preprocessor includes `<bits/types.h>`; the public uClibc header that includes this bits/sys header, plus Linux kernel ABI compatibility.

## Integration Points

It integrates through the corresponding public libc header, which includes this bits header after setting namespace and feature-test macros. Applications see the resulting ABI through standard headers rather than including this file directly.

## Risks

- ABI drift is the main risk: field order, padding, constant values, or feature-test exposure must remain compatible with the Linux kernel and existing binaries for this architecture.

## Test/Build Signals

- Cross-build uClibc for `arm` and ensure this file is compiled or installed only for the intended architecture path.
- Compile smoke tests should include the owning public header, not this bits header directly, with relevant feature-test macros enabled and disabled.
- ABI checks should compare structure sizes, alignments, field offsets, and constant values against kernel headers or known target baselines.
