# Research: sources/uclibc-ng/libubacktrace/Makefile

## Purpose
Top-level make entry for building the `libubacktrace` sublibrary from within the uClibc source tree.

## Important APIs/Data Structures
- Sets `top_srcdir` and `top_builddir` to parent paths.
- Includes `Rules.mak`, local `Makefile.in`, and global `Makerules`.
- Defines `all: libs` as the default target.

## Control Flow
GNU make reads global rules, local object/library declarations from `Makefile.in`, then `Makerules` supplies the common `libs` target behavior.

## Dependencies
Depends on parent `Rules.mak`, `Makerules`, and the variables/rules declared in `libubacktrace/Makefile.in`.

## Integration Points
Used when invoking make from the `libubacktrace` directory. It delegates all source selection and clean logic to `Makefile.in`.

## Risks
Incorrect relative `top_srcdir`/`top_builddir` breaks includes and output paths. This file assumes it is executed from `sources/uclibc-ng/libubacktrace` or with compatible make context.

## Test/Build Signals
`make -C libubacktrace` should include this file and build the same objects as the global tree build when `UCLIBC_HAS_BACKTRACE` is enabled.
