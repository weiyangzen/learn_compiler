# Research: sources/newlib-cygwin/winsup/cygwin/include/sys/xattr.h

## Purpose

`sources/newlib-cygwin/winsup/cygwin/include/sys/xattr.h` is a compatibility wrapper that exposes Linux-style extended attribute declarations through the standard `xattr.h` path.

## Important APIs/Data Structures

`getxattr`, `setxattr`, `listxattr`, `removexattr`, and related variants from `attr/xattr.h`

## Control Flow

There is no runtime control flow in this header. Inclusion is guarded, then the file delegates to the Cygwin-specific provider header so portable code can include the conventional POSIX/Linux path.

## Dependencies

Direct dependencies are `sys/types.h`, `attr/xattr.h`.

## Integration Points

It integrates source code that expects `xattr.h` with the Cygwin implementation header and the libc build/install include layout.

## Risks

The main risk is ABI or macro drift between the wrapper path and the provider header. Because this file intentionally adds little logic, accidental extra declarations here could create duplicate or inconsistent public interfaces.

## Test/Build Signals

Build signals are successful preprocessing and compilation of consumers including `xattr.h` and the delegated provider header.
