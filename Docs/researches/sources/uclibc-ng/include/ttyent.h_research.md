# Research: sources/uclibc-ng/include/ttyent.h

## Purpose

`sources/uclibc-ng/include/ttyent.h` defines `struct ttyent`, tty database strings, and get/set/end tty entry functions. In this subset it should be read as part of the tty database API surface, not as an implementation file.

## Important APIs and Data Structures

Key macros/constants include:
- `#define _TTYENT_H 1`
- `#define _PATH_TTYS "/etc/ttys"`
- `#define _TTYS_OFF "off"`
- `#define _TTYS_ON "on"`
- `#define _TTYS_SECURE "secure"`
- `#define _TTYS_WINDOW "window"`
- `#define TTY_ON 0x01 /* enable logins (start ty_getty program) */`
- `#define TTY_SECURE 0x02 /* allow uid of 0 to login */`

Important type declarations include:
- `struct ttyent {`

Exported or inline callable declarations include:
- `extern struct ttyent *getttyent (void) __THROW;`
- `extern struct ttyent *getttynam (const char *__tty) __THROW;`
- `extern int setttyent (void) __THROW;`
- `extern int endttyent (void) __THROW;`

## Control Flow

The first control stage is the include guard or local guard macro (`_TTYENT_H`, `_PATH_TTYS`, `_TTYS_OFF`), preventing duplicate declarations in large include graphs. After preprocessing, consumers see declarations; runtime behavior lives in libc implementation objects, inline expansions, or kernel syscalls depending on the API.

## Dependencies

Direct dependencies are: `#include <features.h>`.

## Integration Points

Login/session tools use it to read `/etc/ttys` style terminal policy data.

## Risks

The backing database path and optional fields are historical; portability depends on libc implementation support.

## Test and Build Signals

Useful signals are to preprocess a small translation unit that includes `<ttyent.h>` under the target uClibc-ng configuration; compile declarations with warnings enabled to catch prototype, typedef, and attribute mismatches.
