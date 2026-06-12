# Research: sources/uclibc-ng/libc/sysdeps/linux/common/bits/byteswap-common.h

## Purpose
Defines common Linux/uClibc byte-swap helpers for use behind the public header guarded by `_NETINET_IN_H`. In this subset it supplies common constant and compiler-assisted byte swapping primitives.

## Important APIs/Data Structures
Important extracted symbols include `_BITS_BYTESWAP_H`, `__bswap_constant_16`, `__bswap_constant_32`, `__bswap_32`, `__bswap_constant_64`, `__bswap_64`, `__bswap_constant_16`, `__bswap_32`, `__GNUC_PREREQ`, `__bswap_constant_64`.

## Control Flow
There is no standalone runtime flow. The preprocessor enforces include context, evaluates feature-test and architecture guards (`!defined _BYTESWAP_H && !defined _NETINET_IN_H && !defined _ENDIAN_H`, `_BITS_BYTESWAP_H`, `__GNUC__`, `__GNUC_PREREQ (4`, `3)`, `__GNUC_PREREQ (2`, `0)`), and exposes constants, typedefs, structures, or inline helpers accordingly.

## Dependencies
Local include dependencies are `<features.h>`, `<bits/types.h>`, `<bits/byteswap-16.h>`. It also depends on the surrounding uClibc feature macro environment and, where applicable, target architecture overrides.

## Integration Points
This header is consumed by libc public headers and syscall wrappers that need the same Linux ABI constants or data layouts as user applications.

## Risks
Because this is ABI surface, numeric constant drift, structure padding changes, missing feature guards, or direct inclusion outside the intended public header can break source compatibility or binary/kernel interoperability.

## Test/Build Signals
Signals are primarily build and ABI checks: compile the owning public header under strict, POSIX, GNU/MISC, large-file, and target-specific configurations; run the relevant libc syscall or library tests that consume these constants and structures.

