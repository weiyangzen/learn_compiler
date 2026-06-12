# Research: sources/uclibc-ng/include/sys/syslog.h

## Purpose

`sources/uclibc-ng/include/sys/syslog.h` defines syslog priorities, facilities, masks, option flags, code tables, and logging function declarations. In this subset it should be read as part of the syslog client API surface, not as an implementation file.

## Important APIs and Data Structures

Key macros/constants include:
- `#define _SYS_SYSLOG_H 1`
- `#define __need___va_list`
- `#define _PATH_LOG "/dev/log"`
- `#define LOG_EMERG 0 /* system is unusable */`
- `#define LOG_ALERT 1 /* action must be taken immediately */`
- `#define LOG_CRIT 2 /* critical conditions */`
- `#define LOG_ERR 3 /* error conditions */`
- `#define LOG_WARNING 4 /* warning conditions */`

Important type declarations include:
- `typedef struct _code {`

Exported or inline callable declarations include:
- `extern void closelog (void);`
- `extern void openlog (const char *__ident, int __option, int __facility);`
- `extern int setlogmask (int __mask) __THROW;`
- `extern void syslog (int __pri, const char *__fmt, ...) __attribute__ ((__format__ (__printf__, 2, 3)));`
- `extern void vsyslog (int __pri, const char *__fmt, __gnuc_va_list __ap) __attribute__ ((__format__ (__printf__, 2, 0)));`

## Control Flow

The first control stage is the include guard or local guard macro (`_SYS_SYSLOG_H`, `__need___va_list`, `_PATH_LOG)`, `preventing duplicate declarations in large include graphs. Feature-test branches such as __USE_BSD` select which typedefs, aliases, or extension prototypes become visible. After preprocessing, consumers see declarations; runtime behavior lives in libc implementation objects, inline expansions, or kernel syscalls depending on the API.

## Dependencies

Direct dependencies are: `#include <features.h>`, `#include <stdarg.h>`.

## Integration Points

It backs both `<syslog.h>` and direct `<sys/syslog.h>` users, linking application logging calls to uClibc-ng's `/dev/log` client implementation.

## Risks

Risks include format-attribute preservation, priority/facility macro compatibility, global `CODE` tables under feature modes, and accidentally exposing BSD names in strict profiles.

## Test and Build Signals

Useful signals are to preprocess a small translation unit that includes `<sys/syslog.h>` under the target uClibc-ng configuration; compile declarations with warnings enabled to catch prototype, typedef, and attribute mismatches.
