# Research: sources/newlib-cygwin/newlib/libc/machine/aarch64/sys/fcntl.h

## Purpose
provides the AArch64 system `fcntl` wrapper and binary-mode constants.

## Important APIs/Data Structures
Macros observed: `O_BINARY`, `_FBINARY`, `_SYS_FCNTL_H_`.

## Control Flow
Compile-time only: an include guard defines AArch64 binary-mode macros and then includes the default system `fcntl` definitions.

## Dependencies
Observed includes: `<sys/_default_fcntl.h>`.

## Integration Points
This header integrates AArch64 targets with default newlib file-control flags while exposing `_FBINARY`/`O_BINARY` compatibility constants.

## Risks
Flag-value mismatches affect open-mode portability and can break code expecting binary/text mode constants to be harmless on this target.

## Test/Build Signals
Signals are header compile tests and file-open flag tests verifying `O_BINARY` is defined and compatible with the default flag set.
