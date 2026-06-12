# Research: sources/uclibc-ng/include/ucontext.h

## Purpose

`sources/uclibc-ng/include/ucontext.h` declares context capture, restore, creation, and swap functions around architecture-defined `ucontext_t`. In this subset it should be read as part of the user context switching API surface, not as an implementation file.

## Important APIs and Data Structures

Key macros/constants include:
- `#define _UCONTEXT_H 1`

Exported or inline callable declarations include:
- `extern int getcontext (ucontext_t *__ucp) __THROWNL;`
- `extern int setcontext (const ucontext_t *__ucp) __THROWNL;`
- `extern int swapcontext (ucontext_t *__restrict __oucp, const ucontext_t *__restrict __ucp) __THROWNL;`
- `extern void makecontext (ucontext_t *__ucp, void (*__func) (void), int __argc, ...) __THROW;`

## Control Flow

The first control stage is the include guard or local guard macro (`_UCONTEXT_H`), preventing duplicate declarations in large include graphs. After preprocessing, consumers see declarations; runtime behavior lives in libc implementation objects, inline expansions, or kernel syscalls depending on the API.

## Dependencies

Direct dependencies are: `#include <features.h>`, `#include <sys/ucontext.h>`.

## Integration Points

Coroutine libraries and legacy user-level threading code include it, relying on `sys/ucontext.h` for register layout. libc implementation must coordinate with signal frame and stack conventions.

## Risks

`ucontext` is obsolete on some systems and extremely architecture-sensitive. Register layouts, stack alignment, and non-returning control transfers are major correctness risks.

## Test and Build Signals

Useful signals are to preprocess a small translation unit that includes `<ucontext.h>` under the target uClibc-ng configuration; compile declarations with warnings enabled to catch prototype, typedef, and attribute mismatches.
