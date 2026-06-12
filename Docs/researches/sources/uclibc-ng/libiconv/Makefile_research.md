# Research: sources/uclibc-ng/libiconv/Makefile

## Purpose
Top-level build entry for the standalone libiconv subdirectory in uClibc-ng. It wires this directory into the shared uClibc make rules.

## Important APIs/Data Structures
Sets `top_srcdir` and `top_builddir` to `../`, includes `Rules.mak`, defines `all: libs`, includes local `Makefile.in`, and finally includes the global `Makerules`.

## Control Flow
Make evaluates global rules first, exposes the `libs` target as the default build, pulls in libiconv-specific source/object declarations from `Makefile.in`, then delegates build recipes and shared target behavior to `Makerules`.

## Dependencies
Depends on the repository-level `Rules.mak`, `Makerules`, and this directory's `Makefile.in`. It assumes it is invoked from `libiconv/` or with compatible make paths.

## Integration Points
This file is the bridge between the global uClibc build and the libiconv-specific object lists. It does not list sources itself; `Makefile.in` owns feature-gated source selection.

## Risks
Incorrect `top_srcdir`/`top_builddir` values would break all included rules. Any new libiconv build logic should usually go in `Makefile.in`, not here, to preserve the common directory wrapper pattern.

## Test/Build Signals
Build signal is `make` in the libiconv directory reaching the global `libs` target and consuming `libiconv-a-y`/`libiconv-so-y` from `Makefile.in`.
