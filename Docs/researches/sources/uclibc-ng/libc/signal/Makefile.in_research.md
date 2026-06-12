# Research: sources/uclibc-ng/libc/signal/Makefile.in

## Purpose

`sources/uclibc-ng/libc/signal/Makefile.in` is the uClibc-ng build entry point for the `signal` subset. It wires the local source list into the libc object build without carrying runtime code.

## Important APIs and Data Structures

The important variables are `top_srcdir`, `top_builddir`, `subdirs`, `CSRC-y`, `output/source directory variables`, `object lists`, `libc-y or libc-$(...)`, `and objclean-y. The source set is allocrtsig.c killpg.c sigaction.c sigaddset.c ... plus optional obsolete/legacy signal files and non-threaded raise.c. The build gate is signal subsystem configuration`, `threading`, `arch overrides`, `and legacy feature options`.

## Control Flow

The top-level make recursion enters this directory, includes `Rules.mak`, this local `Makefile.in`, and `Makerules`, then expands the selected C sources into object paths and appends them to the libc build. The clean target removes generated `.o` and `.os` files from the matching build output directory.

## Dependencies

It depends on the shared uClibc-ng make infrastructure, configuration variables, and the adjacent C source files only. There is no C-level dependency because the file is declarative make metadata.

## Integration Points

It integrates `signal` with the aggregate libc archive/shared-object build and exposes the selected objects to the rest of uClibc-ng. It removes architecture-provided objects from the generic source list and adds unwind-table flags for `raise.c` when backtracing is enabled.

## Risks

The main risk is configuration drift: adding, removing, or renaming a C file without updating `CSRC-y` or the gate can silently omit an API from libc or include code under the wrong feature option. Clean rules also need to match the output directory to avoid stale objects.

## Test and Build Signals

Useful signals are `make V=1` for object selection, config builds that toggle the relevant feature gate, and `make clean` or the per-directory clean target to confirm object cleanup. There is no standalone unit test for this make fragment.
