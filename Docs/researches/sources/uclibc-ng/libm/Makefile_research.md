# Research: sources/uclibc-ng/libm/Makefile

## Purpose
Top-level libm directory make wrapper that connects local math-library declarations to the global uClibc build system.

## Important APIs/Data Structures
Defines `top_srcdir=../`, `top_builddir=../`, includes `Rules.mak`, makes `libs` the default `all` target, includes `Makefile.in`, and then includes `Makerules`.

## Control Flow
Global rules establish configuration and recipes, `Makefile.in` contributes math source/object variables, and `Makerules` consumes them to build libraries.

## Dependencies
Depends on repository-level `Rules.mak`, local `Makefile.in`, and global `Makerules`.

## Integration Points
This is the stable entry point for building libm from its subdirectory. Architecture and feature decisions live in `Makefile.in` and arch `Makefile.arch` files.

## Risks
Path assumptions require the file to remain one directory below the top build/source directory. Adding source lists here would bypass existing feature gates.

## Test/Build Signals
Build signal is `make` in `libm/` reaching `libs` and consuming `libm-a-y`/`libm-so-y` from included files.
