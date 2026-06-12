# Research: sources/uclibc-ng/include/sys/vfs.h

## Purpose

`sources/uclibc-ng/include/sys/vfs.h` forwards to `<sys/statfs.h>`. In this subset it should be read as part of the vfs compatibility wrapper surface, not as an implementation file.

## Important APIs and Data Structures

This file is a forwarding or compatibility header with no local API beyond the included header it selects.

## Control Flow

The control flow is intentionally shallow: inclusion immediately delegates to another header or exposes constants without local branching. There is no runtime control flow in this file; its effect is through preprocessing and type/name visibility.

## Dependencies

Direct dependencies are: `#include <sys/statfs.h>`.

## Integration Points

It supports code that uses Linux/BSD `sys/vfs.h` for filesystem statistics.

## Risks

Risk is low, but it exposes Linux-specific statfs rather than portable statvfs semantics.

## Test and Build Signals

Useful signals are to preprocess a small translation unit that includes `<sys/vfs.h>` under the target uClibc-ng configuration.
