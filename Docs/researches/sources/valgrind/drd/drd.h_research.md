# Research: sources/valgrind/drd/drd.h

## Purpose
`drd.h` is DRD's public client annotation header. It exposes macros that client programs can compile into their code to query DRD thread IDs, suppress or trace memory ranges, name threads, and describe user-defined synchronization. It also defines the public client request numeric ABI consumed by `drd_clientreq.c`.

## Important APIs/Data Structures
The key APIs are macros around `VALGRIND_DO_CLIENT_REQUEST_STMT` and `VALGRIND_DO_CLIENT_REQUEST_EXPR`, including `DRD_GET_VALGRIND_THREADID`, `DRD_GET_DRD_THREADID`, `DRD_IGNORE_VAR`, `DRD_TRACE_VAR`, `ANNOTATE_HAPPENS_BEFORE`, `ANNOTATE_HAPPENS_AFTER`, semaphore annotations, rwlock annotations, and memory recording toggles. The exported enum beginning with `VG_USERREQ__DRD_CLEAN_MEMORY` is the important data contract; comments warn that request order is ABI and must not be changed.

## Control Flow
The header has no runtime control flow of its own. Macro expansion emits Valgrind client requests into the client program. At runtime, `drd_clientreq.c` dispatches those request IDs to DRD internals such as suppression, tracing, hb annotations, rwlocks, semaphores, and thread naming.

## Dependencies
The only direct include is `valgrind.h`. The macro set intentionally overlaps with Helgrind names, using `__HELGRIND_H` guards and undef blocks so both annotation headers can coexist.

## Integration Points
This file is the public entry point for application code and is paired with `drd_clientreq.h` and `drd_clientreq.c`. The `VG_USERREQ__DRD_ANNOTATION_UNIMP` and `VG_USERREQ__HELGRIND_ANNOTATION_UNIMP` paths integrate with `drd_error.c` to report annotations that DRD does not implement.

## Risks
The request enum is ABI-sensitive; reordering or deleting entries can break already-compiled clients. Some macros are deliberate no-ops because DRD already models that synchronization by default; changing them to emit requests could alter reports. Barrier annotation macros currently report unimplemented annotations rather than modeling barriers.

## Test/Build Signals
Build coverage must compile this header from both C and C++ clients. Runtime signals include correct dispatch of request IDs in `drd_clientreq.c` and expected `UnimpDrdClReq` diagnostics for unimplemented macros.
