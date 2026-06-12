# Research: sources/valgrind/mpi/mpiwrap_type_test.c

## Purpose
This MPI test validates `libmpiwrap.c` datatype traversal by comparing the wrapper's `walk_type` byte coverage with what the MPI implementation actually transfers in a self-send/self-receive.

## Important APIs and Data Structures
Helper constructors build datatypes: `tycon_Contiguous`, `tycon_Struct2`, `tycon_Vector`, `tycon_HVector`, `tycon_Indexed2`, and `tycon_HIndexed2`. `sendToMyself` allocates send/receive/reference buffers and calls an externally obtained `walk_type` function pointer. `characterise` renders bytes as `D`, `.`, or `?`.

## Control Flow
`main` first requires `RUNNING_ON_VALGRIND` and `MPIWRAP_DEBUG=initkludge`. It obtains `walk_type_fn` from the wrapped `MPI_Init` return value, checks rank/size, and rank 0 runs many `TRY` cases over derived and predefined MPI datatypes. Each case optionally commits/frees the type, sends zeroed data to itself, receives into an `0xFF` buffer, asks `walk_type` to mark a second buffer, and compares byte-by-byte coverage.

## Dependencies
The test depends on MPI, Valgrind Memcheck headers, `RUNNING_ON_VALGRIND`, the wrapper's `initkludge` behavior, and legacy MPI type APIs such as `MPI_Type_struct`, `MPI_Type_hvector`, `MPI_Type_lb`, `MPI_Type_ub`, and `MPI_Type_extent`.

## Integration Points
It is distributed by the MPI Makefile as a validation program for the wrapper's datatype walker. It directly exercises the externally visible `mpiwrap_walk_type_EXTERNALLY_VISIBLE` function through the `MPI_Init` hack.

## Risks
The comment notes the `MPI_Init` function-pointer trick does not work on 64-bit platforms because `MPI_Init` returns `int`. MPI implementations differ in predefined Fortran and pair datatypes, so several cases are conditional or commented out.

## Test/Build Signals
A valid run must be under Valgrind with `MPIWRAP_DEBUG=initkludge`; otherwise it exits with an error. Passing datatype cases print `SUCCESS` and matching `libmpiwrap=` and `MPI library=` byte maps.
