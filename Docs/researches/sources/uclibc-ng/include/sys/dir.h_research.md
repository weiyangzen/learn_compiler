# Research: sources/uclibc-ng/include/sys/dir.h

## Purpose

`sources/uclibc-ng/include/sys/dir.h` provides the historical `<sys/dir.h>` compatibility wrapper by including `<dirent.h>` and aliasing `direct` to `dirent`. In this subset it should be read as part of the directory compatibility API surface, not as an implementation file.

## Important APIs and Data Structures

Key macros/constants include:
- `#define _SYS_DIR_H 1`
- `#define direct dirent`

## Control Flow

The first control stage is the include guard or local guard macro (`_SYS_DIR_H`), preventing duplicate declarations in large include graphs. There is no runtime control flow in this file; its effect is through preprocessing and type/name visibility.

## Dependencies

Direct dependencies are: `#include <features.h>`, `#include <dirent.h>`.

## Integration Points

It supports old BSD/System V code while routing modern directory operations through the standard dirent interface.

## Risks

The risk is mainly namespace compatibility: changing the alias or include order can break legacy sources that still refer to `struct direct`.

## Test and Build Signals

Useful signals are to preprocess a small translation unit that includes `<sys/dir.h>` under the target uClibc-ng configuration.
