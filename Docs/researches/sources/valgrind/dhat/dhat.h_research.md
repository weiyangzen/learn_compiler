# Research: sources/valgrind/dhat/dhat.h

## Purpose

`dhat.h` is the public client header for DHAT user annotations. It defines DHAT-specific Valgrind client request codes and macros that programs can call to record ad-hoc weighted events or request per-byte access histograms for larger heap blocks.

## Important APIs/data structures

- `Vg_DHATClientRequest` enumerates request IDs based on `VG_USERREQ_TOOL_BASE('D','H')`.
- `VG_USERREQ__DHAT_AD_HOC_EVENT` records a weighted synthetic event in ad-hoc mode.
- `VG_USERREQ__DHAT_HISTOGRAM_MEMORY` asks DHAT to allocate histogram tracking for a heap block larger than the normal automatic threshold.
- `_VG_USERREQ__DHAT_COPY` is reserved for DHAT internals and used by copy-mode replacement code.
- `DHAT_AD_HOC_EVENT(weight)` emits a statement client request with the supplied weight.
- `DHAT_HISTOGRAM_MEMORY(address)` emits a statement client request for the supplied heap address.

## Control flow

Client code includes this header and invokes the macros. Outside Valgrind, the base client request machinery compiles to a benign sequence as defined by `valgrind.h`. Under DHAT, `dh_main.c` receives the request in `dh_handle_client_request` and dispatches by request code. Ad-hoc requests are accepted only in `--mode=ad-hoc`; histogram requests locate a live heap block and allocate histogram metadata if size constraints are met.

## Dependencies

The header depends on `valgrind.h` for `VALGRIND_DO_CLIENT_REQUEST_STMT` and user request base macros. It is intentionally separately licensed with a BSD-style notice so client programs can include it without adopting the GPL terms that cover the rest of Valgrind.

## Integration points

The DHAT implementation in `dh_main.c` consumes these request codes. `dh_replace_strmem.c` uses the internal copy request. Tests `ad-hoc.c`, `basic.c`, and `user_histo1.cpp` include this header to exercise ignored ad-hoc events in heap mode, accepted ad-hoc mode events, and user histogram requests.

## Risks

The comment block contains a copied note naming `memcheck.h`, which can confuse license readers even though the guard and APIs are DHAT-specific. `_VG_USERREQ__DHAT_COPY` is deliberately marked internal; public use would be unsupported. Histogram requests require addresses inside active DHAT-tracked heap blocks and have lower/upper size constraints enforced elsewhere.

## Test/build signals

Compilation of C and C++ tests that include `dhat/dhat.h` is the main build signal. Runtime signals are successful ad-hoc event totals, warning output for invalid histogram requests, and no effect from ad-hoc calls when DHAT is not in ad-hoc mode.
