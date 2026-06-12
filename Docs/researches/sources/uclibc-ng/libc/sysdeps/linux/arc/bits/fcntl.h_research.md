# Research: sources/uclibc-ng/libc/sysdeps/linux/arc/bits/fcntl.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/arc/bits/fcntl.h` defines fcntl/open flag constants and lock structures for the uClibc-ng arc Linux ABI. It is included indirectly by public libc headers or internal architecture code so C and assembly consumers see the target-specific layout and constants.

## Important APIs/Data Structures

- Includes: `<sys/types.h>`, `<bits/uio.h>`, `<bits/fcntl-linux.h>`.
- Defines macros/constants such as `O_ACCMODE`, `O_RDONLY`, `O_WRONLY`, `O_RDWR`, `O_CREAT`, `O_EXCL`, `O_NOCTTY`, `O_TRUNC`, `O_APPEND`, `O_NONBLOCK`, `O_NDELAY`, `O_SYNC`, `O_FSYNC`, `O_ASYNC`, `O_DIRECTORY`, `O_NOFOLLOW`.
- Declares data records including `flock`, `flock64`, `iovec`.
- References external entry points `readahead`, `sync_file_range`, `vmsplice`, `splice`, `tee`.

## Control Flow

There is no runtime control flow; inclusion order and preprocessor branches define the observable behavior. Conditional paths include `#ifndef _FCNTL_H`, `#ifdef __USE_GNU`, `#ifdef __USE_XOPEN2K8`, `#ifdef __USE_GNU`, `#ifdef __USE_LARGEFILE64`, `#if defined __USE_POSIX199309 || defined __USE_UNIX98`, `#ifndef __USE_FILE_OFFSET64`, `#if defined __USE_BSD || defined __USE_XOPEN2K`, which select namespace exposure, feature availability, ABI variants, or compiler-specific definitions.

## Dependencies

This file depends on preprocessor includes `<sys/types.h>`, `<bits/uio.h>`, `<bits/fcntl-linux.h>`; the public uClibc header that includes this bits/sys header, plus Linux kernel ABI compatibility.

## Integration Points

It integrates through the corresponding public libc header, which includes this bits header after setting namespace and feature-test macros. Applications see the resulting ABI through standard headers rather than including this file directly.

## Risks

- ABI drift is the main risk: field order, padding, constant values, or feature-test exposure must remain compatible with the Linux kernel and existing binaries for this architecture.

## Test/Build Signals

- Cross-build uClibc for `arc` and ensure this file is compiled or installed only for the intended architecture path.
- Compile smoke tests should include the owning public header, not this bits header directly, with relevant feature-test macros enabled and disabled.
- ABI checks should compare structure sizes, alignments, field offsets, and constant values against kernel headers or known target baselines.
