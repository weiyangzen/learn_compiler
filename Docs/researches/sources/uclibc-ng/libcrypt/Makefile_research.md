# Research: sources/uclibc-ng/libcrypt/Makefile

## Purpose

`libcrypt/Makefile` is the top-level make entry for building uClibc-ng's `libcrypt` directory. It anchors the library directory to the shared build system, sets top-level source and build roots, and delegates actual object selection and rules to `Makefile.in` plus global makerules.

## Important APIs and Data Structures

- `top_srcdir=../` and `top_builddir=../` define this directory's relationship to the uClibc-ng tree.
- `include $(top_builddir)Rules.mak` imports global configuration, compiler flags, and feature variables.
- `all: libs` makes the default target build libraries.
- `include Makefile.in` imports the libcrypt-specific source list and object rules.
- `include $(top_srcdir)Makerules` imports common build targets and recipes.

## Control Flow

Make starts by loading `Rules.mak`, `which supplies the global build environment. The default all target depends on libs`, `a target defined by the common uClibc build machinery. Makefile.in contributes libcrypt sources`, `objects`, `and cleanup entries. Finally`, `Makerules` supplies the generic rules that consume those variables to produce archives and shared objects.

## Dependencies

This makefile depends on the parent directory's `Rules.mak` and `Makerules` files and on the local `Makefile.in`. It assumes it is invoked from `sources/uclibc-ng/libcrypt` or with make variables that preserve the relative top source and build directory layout.

## Integration Points

The file integrates `libcrypt` into the standard uClibc build by declaring `all: libs` and including the same rules stack used by other library subdirectories. It is the entry point for direct builds of the subdirectory and for recursive builds that descend into `libcrypt`.

## Risks

Because the file hardcodes `../ for both top source and build directories`, `unusual out-of-tree invocation patterns may require the parent build system to override or enter with the expected working directory. The file itself contains no source selection logic; if Rules.mak`, `Makerules`, `or Makefile.in change contract`, `this wrapper may silently stop producing the expected libs` target.

## Test and Build Signals

Build signals include `make in the libcrypt directory loading Rules.mak`, `Makefile.in`, `and Makerules without missing-include errors`, `and the all target resolving to the common libs build. A clean direct build should produce the configured libcrypt archive/shared outputs through variables defined in Makefile.in`.
