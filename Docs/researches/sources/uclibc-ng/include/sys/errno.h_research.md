# Research: sources/uclibc-ng/include/sys/errno.h

## Purpose

`sources/uclibc-ng/include/sys/errno.h` forwards `<sys/errno.h>` users to the canonical `<errno.h>` definitions. In this subset it should be read as part of the errno wrapper surface, not as an implementation file.

## Important APIs and Data Structures

This file is a forwarding or compatibility header with no local API beyond the included header it selects.

## Control Flow

The control flow is intentionally shallow: inclusion immediately delegates to another header or exposes constants without local branching. There is no runtime control flow in this file; its effect is through preprocessing and type/name visibility.

## Dependencies

Direct dependencies are: `#include <errno.h>`.

## Integration Points

It exists for source compatibility with code that includes the sys-prefixed historical path.

## Risks

The risk is low, but duplicate or divergent errno definitions would be severe because errno numbers are global ABI constants.

## Test and Build Signals

Useful signals are to preprocess a small translation unit that includes `<sys/errno.h>` under the target uClibc-ng configuration.
