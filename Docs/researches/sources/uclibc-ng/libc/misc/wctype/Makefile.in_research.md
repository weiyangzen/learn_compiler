# Research: sources/uclibc-ng/libc/misc/wctype/Makefile.in

## Purpose

`sources/uclibc-ng/libc/misc/wctype/Makefile.in` is the uClibc-ng build entry point for the `wctype` subset. It wires the local source list into the libc object build without carrying runtime code.

## Important APIs and Data Structures

The important variables are `top_srcdir`, `top_builddir`, `subdirs`, `CSRC-y`, `output/source directory variables`, `object lists`, `libc-y or libc-$(...)`, `and objclean-y. The source set is standard wide classifiers/mappers and _l xlocale variants generated from COM_SRC. The build gate is UCLIBC_HAS_WCHAR and UCLIBC_HAS_XLOCALE`.

## Control Flow

The top-level make recursion enters this directory, includes `Rules.mak`, this local `Makefile.in`, and `Makerules`, then expands the selected C sources into object paths and appends them to the libc build. The clean target removes generated `.o` and `.os` files from the matching build output directory.

## Dependencies

It depends on the shared uClibc-ng make infrastructure, configuration variables, and the adjacent C source files only. There is no C-level dependency because the file is declarative make metadata.

## Integration Points

It integrates `wctype` with the aggregate libc archive/shared-object build and exposes the selected objects to the rest of uClibc-ng. It builds one wrapper per classifier/mapper and optionally one locale-explicit wrapper per API.

## Risks

The main risk is configuration drift: adding, removing, or renaming a C file without updating `CSRC-y` or the gate can silently omit an API from libc or include code under the wrong feature option. Clean rules also need to match the output directory to avoid stale objects.

## Test and Build Signals

Useful signals are `make V=1` for object selection, config builds that toggle the relevant feature gate, and `make clean` or the per-directory clean target to confirm object cleanup. There is no standalone unit test for this make fragment.
