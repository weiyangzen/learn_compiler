# Research: sources/uclibc-ng/libc/sysdeps/linux/csky/bits/fcntl.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/csky/bits/fcntl.h` is a CSKY uClibc header for fcntl/open flag ABI. It publishes constants, types, prototypes, or architecture feature macros that other libc files include to match the kernel/user ABI.

## Important APIs and Data Structures

Public prototypes include `readahead`, `sync_file_range`, `vmsplice`, `splice`, `tee`.

Data declarations cover structs `flock`, `flock64`, `iovec`.

Important macros/constants include `O_ACCMODE`, `O_RDONLY`, `O_WRONLY`, `O_RDWR`, `O_CREAT`, `O_EXCL`, `O_NOCTTY`, `O_TRUNC`, `O_APPEND`, `O_NONBLOCK`, `O_NDELAY`, `O_SYNC`, `O_FSYNC`, `O_ASYNC`.

## Control Flow

There is no runtime control flow. Preprocessor guards select declarations and constants for the active architecture/configuration, and including translation units consume those definitions during compilation.

## Dependencies

Includes used by this file are `sys/types.h`, `bits/uio.h`, `bits/fcntl-linux.h`.

As a CSKY sysdeps file, it depends on the CSKY register ABI, compiler predefined macros, and adjacent CSKY bits headers.

## Integration Points

This header is included by CSKY libc source or by installed user-facing headers, so its definitions must stay ABI-compatible with the Linux kernel and uClibc public headers.

## Risks

Header drift from the kernel ABI or from uClibc feature macros can break source compatibility or produce wrong structure sizes for applications.

Architecture-local constants must stay consistent with the compiler ABI and the Linux kernel port for that architecture.

## Test and Build Signals

Cross-build the CSKY uClibc port and verify compiler/assembler acceptance of the port-specific headers or assembly.

Compile smoke tests that include the header with representative feature macros and check structure sizes/constants against kernel headers.
