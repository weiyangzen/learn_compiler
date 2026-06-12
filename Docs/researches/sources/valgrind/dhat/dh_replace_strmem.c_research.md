# Research: sources/valgrind/dhat/dh_replace_strmem.c

## Purpose

`dh_replace_strmem.c` adapts Valgrind's shared string/memory replacement implementation for DHAT copy profiling. It defines the hook that records copy lengths, then includes the common replacement source so functions such as `memcpy`, `memmove`, `strcpy`, and related routines can report copy events to DHAT.

## Important APIs/data structures

- `RECORD_COPY(_qzz_len)` is the key macro. It emits a Valgrind client request statement using `_VG_USERREQ__DHAT_COPY`.
- `_VG_USERREQ__DHAT_COPY` is declared in `dhat.h` as an internal DHAT request code.
- `../shared/vg_replace_strmem.c` supplies the replacement implementations and calls `RECORD_COPY` at copy sites.

This file has no local runtime data structures; it is a configuration wrapper around shared replacement code.

## Control flow

The preprocessor includes `dhat.h`, defines `RECORD_COPY`, and then includes the shared replacement implementation. At runtime, intercepted string/memory functions run on the simulated CPU. Whenever the shared implementation reaches a copy accounting point, `RECORD_COPY` sends the copied byte count to the active Valgrind tool. `dh_main.c` receives the request in `dh_handle_client_request` and, when `--mode=copy` is active, records a synthetic `Block`-like event with the copy length as `req_szB`.

## Dependencies

The file depends on `dhat.h` for client request constants and on the shared Valgrind replacement source for actual function bodies. Its behavior also depends on `dh_main.c` accepting `_VG_USERREQ__DHAT_COPY` only in copy mode.

## Integration points

The build must compile this wrapper as DHAT's preloaded replacement object. The `copy.c` regression test is the direct integration test: it calls many copy routines and expects aggregate copy sizes/blocks in DHAT output. The filter script `filter_copy` intentionally fuzzes totals because the runtime can perform incidental copies outside the test's explicit calls.

## Risks

Because this file includes a shared C implementation after defining a macro, changes to `vg_replace_strmem.c` can silently change DHAT behavior. The request code is marked internal; exposing or reusing it outside DHAT would couple external users to implementation details. In non-copy modes, the request is ignored by `dh_main.c`, so tests must ensure mode selection is correct.

## Test/build signals

Build signals are successful compilation of the replacement library and absence of missing macro errors from the included shared file. Runtime signals are `--mode=copy` totals in `copy.stderr.exp` after filtering, plus no Valgrind client-call warnings when ordinary allocation APIs are used during copy-mode runs.
