# Research: sources/uclibc-ng/include/sys/mtio.h

## Purpose

`sources/uclibc-ng/include/sys/mtio.h` defines tape operation structures, constants, and ioctl encodings for Linux tape device control. In this subset it should be read as part of the magnetic tape ioctl ABI surface, not as an implementation file.

## Important APIs and Data Structures

Key macros/constants include:
- `#define _SYS_MTIO_H 1`
- `#define _IOT_mtop /* Hurd ioctl type field. */ \`
- `#define MTRESET 0 /* +reset drive in case of problems. */`
- `#define MTFSF 1 /* Forward space over FileMark,`
- `#define MTBSF 2 /* Backward space FileMark (position before FM). */`
- `#define MTFSR 3 /* Forward space record. */`
- `#define MTBSR 4 /* Backward space record. */`
- `#define MTWEOF 5 /* Write an end-of-file record (mark). */`

Important type declarations include:
- `struct mtop`
- `struct mtget`
- `struct mt_tape_info`
- `struct mtpos`
- `struct mtconfiginfo`

## Control Flow

The first control stage is the include guard or local guard macro (`_SYS_MTIO_H`, `_IOT_mtop`, `_IOT_mtget`), preventing duplicate declarations in large include graphs. Most behavior is compile-time macro expansion, so caller code receives constants, type-generic dispatch, or pointer manipulation rather than callable functions.

## Dependencies

Direct dependencies are: `#include <sys/types.h>`, `#include <sys/ioctl.h>`.

## Integration Points

Backup and device-management tools include it with `sys/ioctl.h` to issue tape operations to character devices. The structures mirror kernel ABI layouts.

## Risks

The risk is structure packing or constant drift against kernel headers. Because this API is device-ioctl oriented, compile success does not guarantee runtime compatibility with a specific driver.

## Test and Build Signals

Useful signals are to preprocess a small translation unit that includes `<sys/mtio.h>` under the target uClibc-ng configuration.
