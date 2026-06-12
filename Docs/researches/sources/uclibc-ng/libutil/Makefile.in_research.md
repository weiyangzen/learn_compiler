# Research: sources/uclibc-ng/libutil/Makefile.in

## Purpose
Defines libutil source discovery, feature-based filtering, object lists, library membership, and clean rules.

## Important APIs/Data Structures
- `CFLAGS-libutil` marks objects as outside libc but inside libutil.
- `libutil_SRC := $(wildcard $(libutil_DIR)/*.c)` gathers all C sources, then filters based on `ARCH_USE_MMU`, `UCLIBC_HAS_PTY`, and utmp/utmpx support.
- `libutil-a-y` and `libutil-so-y` select static/PIC objects.

## Control Flow
Make computes source lists, removes PTY or utmp-dependent files for unsupported configurations, derives object paths, chooses `.os` when `DOPIC=y`, and defines a combined `libutil.oS` compile rule.

## Dependencies
Depends on uClibc feature variables, common compile macro `compile-m`, and all C files in `libutil`.

## Integration Points
Included by `libutil/Makefile` and the top-level build. It controls whether APIs such as `openpty`, `forkpty`, `login`, `logout`, and `logwtmp` are present.

## Risks
Wildcard source collection can accidentally include new C files unless filters are updated. Feature filtering must match headers and exported symbol expectations, especially for no-MMU and no-PTY targets.

## Test/Build Signals
Build matrix should cover `ARCH_USE_MMU`, `UCLIBC_HAS_PTY`, and utmp/utmpx combinations. Symbol checks should confirm unavailable features are omitted from libutil.
