# Research: sources/valgrind/memcheck/mc_replace_strmem.c

## Purpose

This file connects Memcheck-specific overlap-error reporting to the shared Valgrind string and memory replacement implementation. It does not implement replacements directly; instead, it defines a Memcheck callback macro and then includes `../shared/vg_replace_strmem.c`, which supplies replacements for functions such as `strcpy`, `memcpy`, and related string/memory routines that run on the simulated CPU.

## Important APIs And Data Structures

- `RECORD_OVERLAP_ERROR(s, src, dst, len)`: macro used by the shared replacement implementation to report overlapping source and destination ranges.
- `VALGRIND_DO_CLIENT_REQUEST_STMT`: client-request mechanism used to send overlap diagnostics back into Memcheck.
- `_VG_USERREQ__MEMCHECK_RECORD_OVERLAP_ERROR`: Memcheck user request identifier passed by the macro.
- `mc_include.h` and `memcheck.h`: Memcheck headers needed by the request and shared replacement integration.
- `../shared/vg_replace_strmem.c`: included implementation file that provides the actual replacement functions.

No local data structures are declared in this file. Its main interface is the macro contract consumed by the included shared source.

## Control Flow

Compilation first includes Valgrind tool headers, Memcheck headers, and then defines `RECORD_OVERLAP_ERROR`. When the shared replacement code detects an overlap condition, it expands this macro. The macro emits a client request statement with the operation name and the source, destination, and length values.

After the macro is defined, the file includes `../shared/vg_replace_strmem.c`. This inclusion pattern means the shared implementation is compiled in a Memcheck-specific context where overlap errors are routed to `_VG_USERREQ__MEMCHECK_RECORD_OVERLAP_ERROR`.

## Dependencies

The file depends on:

- `pub_tool_basics.h`, `pub_tool_poolalloc.h`, `pub_tool_hashtable.h`, `pub_tool_redir.h`, `pub_tool_tooliface.h`, and `pub_tool_clreq.h`.
- Memcheck declarations from `mc_include.h` and `memcheck.h`.
- The client request mechanism and the `_VG_USERREQ__MEMCHECK_RECORD_OVERLAP_ERROR` request identifier.
- The shared replacement implementation at `../shared/vg_replace_strmem.c`.

Because this file includes another C source file, the macro definition must be visible before inclusion and must match what the shared source expects.

## Integration Points

The primary integration point is the replacement/redirection system for standard string and memory functions. `pub_tool_redir.h` indicates that these replacements are part of Valgrind's function redirection mechanism, while `pub_tool_clreq.h` provides the client-request channel used for reporting.

Within Memcheck, overlap reports are integrated through `_VG_USERREQ__MEMCHECK_RECORD_OVERLAP_ERROR`. The included shared implementation supplies common replacement behavior, and this file specializes the diagnostic hook for Memcheck.

## Risks

- The file relies on a compile-time include of a shared `.c` file. Macro names and expected arguments must stay synchronized with that shared source.
- If `RECORD_OVERLAP_ERROR` is missing, renamed, or has incompatible arguments, overlap diagnostics in replacement string/memory functions can break at compile time or silently misreport.
- The macro passes raw `s`, `src`, `dst`, and `len` values through a client request. Incorrect argument ordering would produce misleading diagnostics.
- Since the replacement functions run on the simulated CPU, any mismatch between redirection behavior and Memcheck reporting can affect user-visible memory-error detection.

## Test And Build Signals

Build signals are straightforward: this file should compile when the shared replacement source is included with the Memcheck-specific macro available. Linkage depends on the shared source generating the redirected replacement symbols.

Runtime test signals should include overlapping `memcpy`-style calls that trigger `_VG_USERREQ__MEMCHECK_RECORD_OVERLAP_ERROR`, plus non-overlapping string/memory operations that should execute through replacements without overlap reports. Tests should also cover that the replacement layer is actually active under Memcheck rather than falling through to uninstrumented libc behavior.
