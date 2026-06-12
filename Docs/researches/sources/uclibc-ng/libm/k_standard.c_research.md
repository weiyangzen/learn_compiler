# Research: sources/uclibc-ng/libm/k_standard.c

## Purpose

This file implements the double-precision libm error-dispatch helper used by wrapper functions for SVID/POSIX/X/Open compatibility behavior.

## Important APIs and Data Structures

The main API is `double __kernel_standard(double x, double y, int type)`. Important data structures are `struct exception`, `_LIB_VERSION`, errno values, type codes, and message output through `WRITE2` when configured.

## Control Flow

The function switches on `type` to map kernel-domain events such as acos domain, log singularity, pow overflow, Bessel domain, and gamma errors into return values, `errno`, optional `matherr` calls, and diagnostic messages for SVID mode.

## Dependencies

It depends on `<math.h>`, `math_private.h`, `<errno.h>`, optional `<stdio.h>` or `<unistd.h>`, and the build-time `__UCLIBC_HAS_*__` feature set controlling `matherr` and I/O behavior.

## Integration Points

Public wrappers call this helper when an IEEE kernel returns a condition that needs historical libm error policy. It separates numerical kernels from ABI-visible error handling.

## Risks

Risks include wrong type-code mapping, errno mismatches for selected standards modes, and format/diagnostic changes that affect legacy applications. Feature macros can significantly alter compiled behavior.

## Test and Build Signals

Signals include wrapper tests under `_LIB_VERSION` modes, errno/matherr regression tests, and builds with and without full stdio or matherr support.
