# Research: sources/uclibc-ng/include/syscall.h

## Purpose

`sources/uclibc-ng/include/syscall.h` forwards `<syscall.h>` to `<sys/syscall.h>`. In this subset it should be read as part of the top-level syscall wrapper surface, not as an implementation file.

## Important APIs and Data Structures

This file is a forwarding or compatibility header with no local API beyond the included header it selects.

## Control Flow

The control flow is intentionally shallow: inclusion immediately delegates to another header or exposes constants without local branching. There is no runtime control flow in this file; its effect is through preprocessing and type/name visibility.

## Dependencies

Direct dependencies are: `#include <sys/syscall.h>`.

## Integration Points

It gives applications the common non-sys-prefixed include path for syscall numbers.

## Risks

Architecture-specific syscall-number drift is inherited from `sys/syscall.h`.

## Test and Build Signals

Useful signals are to preprocess a small translation unit that includes `<syscall.h>` under the target uClibc-ng configuration; keep runtime tests isolated because behavior may be privileged or kernel-specific.
