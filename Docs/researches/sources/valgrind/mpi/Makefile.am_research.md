# Research: sources/valgrind/mpi/Makefile.am

## Purpose
This Automake fragment builds Valgrind's MPI wrapper shared libraries with the MPI compiler rather than the normal project compiler.

## Important APIs and Data Structures
Key variables are overridden bluntly: `CC = $(MPI_CC)` and `DEFS`, `DEFAULT_INCLUDES`, `CPPFLAGS`, `CFLAGS`, and `LDFLAGS` are reset. `mpi_PROGRAMS` conditionally contains primary and secondary `libmpiwrap-<arch>-<os>.so` targets. Per-target variables set `SOURCES`, `CPPFLAGS`, `CFLAGS`, and `LDFLAGS`.

## Control Flow
Automake conditionals add primary and secondary wrapper libraries based on `BUILD_MPIWRAP_PRI` and `BUILD_MPIWRAP_SEC`. OS conditionals mirror the top-level 32/64-bit flag selection. Local install/clean targets delegate to noinst program and dSYM handling.

## Dependencies
It depends on configure-provided MPI variables (`MPI_CC`, `CFLAGS_MPI`, `LDFLAGS_MPI`), Valgrind architecture/OS variables, and `Makefile.all.am`.

## Integration Points
The fragment installs the wrapper libraries into Valgrind's package library directory so MPI programs can preload/use them during Memcheck runs. It also distributes `mpiwrap_type_test.c`.

## Risks
The comments warn the flag logic must stay synchronized with top-level build files and `configure.in`. Resetting compiler variables is intentional but fragile if future build rules expect inherited defaults.

## Test/Build Signals
Successful build produces `libmpiwrap-@VGCONF_ARCH_*-@VGCONF_OS@.so` for configured architectures using the MPI compiler and optional Darwin dSYM outputs.
