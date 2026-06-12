# Research: sources/uclibc-ng/include/sys/types.h

## Purpose

`sources/uclibc-ng/include/sys/types.h` collects common Unix scalar types such as ids, device numbers, sizes, offsets, clocks, sockets, and BSD compatibility aliases. In this subset it should be read as part of the fundamental system typedefs surface, not as an implementation file.

## Important APIs and Data Structures

Key macros/constants include:
- `#define _SYS_TYPES_H 1`
- `#define __need_time_t`
- `#define __need_timer_t`
- `#define __need_clockid_t`
- `#define __need_size_t`
- `#define __BIT_TYPES_DEFINED__ 1`

Important type declarations include:
- `typedef __u_char u_char;`
- `typedef __u_short u_short;`
- `typedef __u_int u_int;`
- `typedef __u_long u_long;`
- `typedef __quad_t quad_t;`
- `typedef __u_quad_t u_quad_t;`
- `typedef __fsid_t fsid_t;`
- `typedef __loff_t loff_t;`

## Control Flow

The first control stage is the include guard or local guard macro (`_SYS_TYPES_H`, `__need_time_t`, `__need_timer_t)`, `preventing duplicate declarations in large include graphs. Feature-test branches such as __USE_BSD`, `__USE_MISC`, `__USE_XOPEN`, `__USE_LARGEFILE64`, `__USE_POSIX` select which typedefs, aliases, or extension prototypes become visible. Most behavior is compile-time macro expansion, so caller code receives constants, type-generic dispatch, or pointer manipulation rather than callable functions.

## Dependencies

Direct dependencies are: `#include <features.h>`, `#include <bits/types.h>`, `#include <time.h>`, `#include <stddef.h>. Use of bits/...` headers means architecture and libc configuration provide part of the ABI contract.

## Integration Points

This header is included by much of the libc surface and by application code before filesystem, IPC, socket, process, or time APIs. It bridges `bits/types.h`, `time.h`, `stddef.h`, and feature-test controlled aliases.

## Risks

Type-width and typedef-visibility mistakes are high-impact ABI risks. Conflicting definitions for `size_t`, `time_t`, `off_t`, `pid_t`, or BSD aliases can break headers that include this file in different feature modes.

## Test and Build Signals

Useful signals are to preprocess a small translation unit that includes `<sys/types.h>` under the target uClibc-ng configuration; build for at least one target architecture because included bits/kernel headers provide ABI-specific layout.
