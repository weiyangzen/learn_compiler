# Research: sources/uclibc-ng/libc/sysdeps/linux/alpha/bits/resource.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/alpha/bits/resource.h` defines resource limit and priority ABI constants for the uClibc-ng alpha Linux ABI. It is included indirectly by public libc headers or internal architecture code so C and assembly consumers see the target-specific layout and constants.

## Important APIs/Data Structures

- Includes: `<bits/types.h>`, `<bits/time.h>`.
- Defines macros/constants such as `RLIMIT_CPU`, `RLIMIT_FSIZE`, `RLIMIT_DATA`, `RLIMIT_STACK`, `RLIMIT_CORE`, `RLIMIT_RSS`, `RLIMIT_NOFILE`, `RLIMIT_OFILE`, `RLIMIT_AS`, `RLIMIT_NPROC`, `RLIMIT_MEMLOCK`, `RLIMIT_LOCKS`, `RLIMIT_SIGPENDING`, `RLIMIT_MSGQUEUE`, `RLIMIT_NICE`, `RLIMIT_RTPRIO`.
- Declares data records including `rlimit`, `rlimit64`, `rusage`, `timeval`.
- Exposes typedefs such as `rlim_t`, `rlim64_t`.
- Declares enumerations including `__rlimit_resource`, `__rusage_who`, `__priority_which`.

## Control Flow

There is no runtime control flow; inclusion order and preprocessor branches define the observable behavior. Conditional paths include `#ifndef _SYS_RESOURCE_H`, `#ifndef __USE_FILE_OFFSET64`, `#ifdef __USE_LARGEFILE64`, `#ifndef __USE_FILE_OFFSET64`, `#ifdef __USE_LARGEFILE64`, `#ifdef __USE_LARGEFILE64`, `#ifdef __USE_GNU`, which select namespace exposure, feature availability, ABI variants, or compiler-specific definitions.

## Dependencies

This file depends on preprocessor includes `<bits/types.h>`, `<bits/time.h>`; the public uClibc header that includes this bits/sys header, plus Linux kernel ABI compatibility.

## Integration Points

It integrates through the corresponding public libc header, which includes this bits header after setting namespace and feature-test macros. Applications see the resulting ABI through standard headers rather than including this file directly.

## Risks

- ABI drift is the main risk: field order, padding, constant values, or feature-test exposure must remain compatible with the Linux kernel and existing binaries for this architecture.

## Test/Build Signals

- Cross-build uClibc for `alpha` and ensure this file is compiled or installed only for the intended architecture path.
- Compile smoke tests should include the owning public header, not this bits header directly, with relevant feature-test macros enabled and disabled.
- ABI checks should compare structure sizes, alignments, field offsets, and constant values against kernel headers or known target baselines.
