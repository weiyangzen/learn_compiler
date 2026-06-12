# Research: sources/uclibc-ng/include/termios.h

## Purpose

`sources/uclibc-ng/include/termios.h` declares POSIX terminal speed, attribute, line-control, process-group, and flow-control functions. In this subset it should be read as part of the terminal attribute API surface, not as an implementation file.

## Important APIs and Data Structures

Key macros/constants include:
- `#define _TERMIOS_H 1`

Important type declarations include:
- `typedef __pid_t pid_t;`

Exported or inline callable declarations include:
- `extern speed_t cfgetospeed (const struct termios *__termios_p) __THROW;`
- `extern speed_t cfgetispeed (const struct termios *__termios_p) __THROW;`
- `extern int cfsetospeed (struct termios *__termios_p, speed_t __speed) __THROW;`
- `extern int cfsetispeed (struct termios *__termios_p, speed_t __speed) __THROW;`
- `extern int cfsetspeed (struct termios *__termios_p, speed_t __speed) __THROW;`
- `extern int tcgetattr (int __fd, struct termios *__termios_p) __THROW;`
- `extern int tcsetattr (int __fd, int __optional_actions, const struct termios *__termios_p) __THROW;`
- `extern void cfmakeraw (struct termios *__termios_p) __THROW;`

## Control Flow

The first control stage is the include guard or local guard macro (`_TERMIOS_H`), preventing duplicate declarations in large include graphs. Feature-test branches such as `__USE_BSD` select which typedefs, aliases, or extension prototypes become visible. After preprocessing, consumers see declarations; runtime behavior lives in libc implementation objects, inline expansions, or kernel syscalls depending on the API.

## Dependencies

Direct dependencies are: `#include <features.h>`, `#include <bits/termios.h>. Use of bits/...` headers means architecture and libc configuration provide part of the ABI contract.

## Integration Points

Terminal programs use it directly and compatibility headers such as `termio.h`/`sys/termios.h` forward to it. It depends on `bits/termios.h` for machine-specific layout and constants.

## Risks

Terminal ABI risk comes from `struct termios layout`, `speed_t values`, `feature-gated cfsetspeed`, and ioctl-backed runtime behavior that must match kernel tty drivers.

## Test and Build Signals

Useful signals are to preprocess a small translation unit that includes `<termios.h>` under the target uClibc-ng configuration; compile declarations with warnings enabled to catch prototype, typedef, and attribute mismatches; build for at least one target architecture because included bits/kernel headers provide ABI-specific layout.
