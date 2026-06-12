# Research: sources/uclibc-ng/libc/sysdeps/linux/mips/posix_fadvise.c

## Purpose

This file implements the MIPS 32-bit/off_t `posix_fadvise` wrapper with the syscall argument ordering and 64-bit offset splitting required by the kernel ABI.

## Important APIs and Data Structures

The public API is `int posix_fadvise(int fd, off_t offset, off_t len, int advice)` when advanced realtime support is enabled. It uses `__NR_fadvise64`/related syscall selection and uClibc syscall macros.

## Control Flow

The wrapper converts `off_t` range arguments into the register layout expected by the MIPS kernel, invokes the fadvise syscall, and returns an errno value style result rather than setting `errno` for normal POSIX semantics.

## Dependencies

It depends on `<fcntl.h>/POSIX fadvise declarations`, `<sys/syscall.h>`, and MIPS syscall alignment rules for 64-bit quantities.

## Integration Points

It integrates file-cache advice APIs with the kernel and is included by `CSRC-$(UCLIBC_HAS_ADVANCED_REALTIME)`.

## Risks

The risk is 64-bit argument ordering/alignment, especially across O32 and large-file variants. Returning POSIX error numbers directly must not be confused with ordinary syscall `-1/errno` behavior.

## Test/Build Signals

Build signals are compilation under advanced realtime configurations. Runtime signals include valid advice returning zero and invalid advice/file descriptor returning the expected positive error code.
