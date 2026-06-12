# Research: sources/uclibc-ng/utils/Makefile.in

## Purpose
Defines target and host utility builds, feature-gated utility selection, per-tool flags, dependency sidecars, install rules, and clean rules.

## Important APIs/Data Structures
- `CFLAGS-utils` injects ldso include paths, runtime loader macros, kernel headers, `NOT_IN_libc`, rpath-link, and static/shared behavior.
- Per-tool flags exist for `ldconfig`, `ldd`, `iconv`, `locale`, and `getconf`.
- `UTILS_CONFIG_FLAGS-y` mirrors ldso cache/ldd/standalone capabilities for host utilities.
- `DEPS-msgfmt`, `DEPS-msgmerge`, and `DEPS-ldconfig` add shared implementation files.
- `utils_OBJ`, `hostutils_OBJ`, and `utils_LOCALE_OBJ` are feature-gated output target lists.

## Control Flow
Make computes target utilities based on `HAVE_SHARED`, `UCLIBC_HAS_LOCALE`, and libintl/libiconv support. Pattern rules compile target utilities against uClibc after `$(libc)` and host utilities with host flags. Install rules place tools under development bin or runtime sbin depending on role.

## Dependencies
Depends on uClibc build variables, libc build output, ldso headers, locale generated headers for host `iconv`, and common `compile.u`/`hcompile.u` macros.

## Integration Points
Controls both target tools installed into the uClibc sysroot and host helper tools used during build workflows.

## Risks
Host and target flags differ substantially; missing `BUILD_CFLAGS-*` can accidentally use target headers for host tools. `xgettext` is installed as a script/file without being in `utils_OBJ`. Conditional static/PIC behavior must match linker support.

## Test/Build Signals
Build matrix should cover shared/static, locale enabled/disabled, and libintl/libiconv enabled/disabled. Installation tests should verify paths for `getconf`, `ldd`, `ldconfig`, `iconv`, `locale`, `msgfmt`, `msgmerge`, and `xgettext`.
