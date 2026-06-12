# Research: sources/valgrind/mpi/libmpiwrap.c

## Purpose
This file implements Valgrind's MPI PMPI wrapper library. Its job is to make Memcheck understand MPI buffer reads and writes, especially typed buffers, receives whose actual byte count is learned from `MPI_Status`, and nonblocking receives completed by later wait/test calls.

## Important APIs and Data Structures
The wrapper uses Valgrind function-wrapping macros (`I_WRAP_SONAME_FNNAME_ZU`, `VALGRIND_GET_ORIG_FN`, `CALL_FN_*`) and Memcheck client requests (`VALGRIND_CHECK_MEM_IS_DEFINED`, `VALGRIND_CHECK_MEM_IS_ADDRESSABLE`, `VALGRIND_MAKE_MEM_DEFINED_IF_ADDRESSABLE`). `Bool`, `Word`, and `UWord` provide local primitive types. `ShadowRequest` maps active `MPI_Request` handles to receive buffer/count/datatype tuples. `walk_type` and `walk_type_array` decompose MPI datatypes into byte ranges for checking or painting.

## Control Flow
Each wrapper calls `before`, checks argument memory according to MPI semantics, disables Valgrind error reporting around the real PMPI call, re-enables it, marks successful output buffers/statuses defined, calls `after`, and returns the PMPI result. Blocking receive paths use a real or fake status, call `PMPI_Get_count`, then define only the received part of the buffer. Nonblocking `Irecv` stores a shadow request; `Wait`, `Waitany`, `Waitall`, `Test`, and `Testall` detect completion through request transitions and status values, then define the corresponding receive buffer and delete the shadow entry.

## Dependencies
It depends on `mpi.h`, pthread mutexes for the shadow table, Valgrind public and Memcheck headers, the PMPI profiling interface, and MPI datatype introspection routines such as `PMPI_Type_get_envelope`, `PMPI_Type_get_contents`, and type extent APIs.

## Integration Points
`Makefile.am` builds this as an MPI wrapper shared library matched against `libmpi*.so*`. `mpiwrap_type_test.c` can retrieve the externally visible walker via the `MPIWRAP_DEBUG=initkludge` path in `PMPI_Init`. MPI applications run under Valgrind rely on these wrappers for meaningful Memcheck diagnostics instead of raw library-internal reports.

## Risks
MPI datatype layout is complex and implementation-specific, especially named struct types, Fortran types, long-double images, and deprecated lower/upper-bound markers. The shadow request table must stay thread-safe and correctly handle cancellations and partial `MPI_ERR_IN_STATUS` completions. `MPI_STATUS_IGNORE` handling requires temporary real status objects, and missed wrappers can either stay silent, warn, or abort depending on `MPIWRAP_DEBUG`.

## Test/Build Signals
Build success requires compiling against the selected MPI implementation. Runtime signals include the `valgrind MPI wrappers` startup banner unless quieted, optional wrapper enter/exit logs under `MPIWRAP_DEBUG=verbose`, correct Memcheck reports for send buffers, and receive buffers becoming defined only after successful receive/completion.
