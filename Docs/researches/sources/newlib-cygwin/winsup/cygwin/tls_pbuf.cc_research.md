# Research: sources/newlib-cygwin/winsup/cygwin/tls_pbuf.cc

## Purpose
This file manages per-thread temporary path buffers for Cygwin. It lazily creates a TLS-local heap and hands out bounded arrays of narrow and wide path buffers used by path conversion code.

## Important APIs/data structures
- `tls_pathbuf::create()` creates the per-thread heap.
- `tls_pathbuf::destroy()` destroys it when present.
- `tmp_pathbuf::c_get()` returns the next narrow `char *` buffer.
- `tmp_pathbuf::w_get()` returns the next wide `PWCHAR` buffer.
- `tls_pbuf` is a macro alias for `_my_tls.locals.pathbufs`, so all counters, heap handles, and buffer pointers are thread-local.

## Control flow
- A caller constructs/uses a `tmp_pathbuf` and requests narrow or wide buffers.
- On first use, `c_get` or `w_get` calls `tls_pathbuf::create`.
- Each getter checks the corresponding counter against `TP_NUM_C_BUFS` or `TP_NUM_W_BUFS`, allocates the indexed buffer from the TLS heap if it has not been allocated yet, then returns the buffer and increments the counter.
- `destroy` tears down the heap; individual buffers are owned by that heap rather than freed separately.

## Dependencies
- Uses Cygwin TLS state from `winsup.h` and buffer shape constants from `tls_pbuf.h`.
- Uses Windows heap APIs `HeapCreate`, `HeapAlloc`, and `HeapDestroy`.
- Uses `NT_MAX_PATH`, `WCHAR`, `PWCHAR`, and fatal error handling through `api_fatal`.

## Integration points
- Path conversion and syscall code can request short-lived path buffers without repeated process heap allocation.
- The object is tied to `_cygtls` lifecycle, so thread cleanup is responsible for calling `destroy` at the right time.

## Risks
- Exceeding the fixed number of buffers is fatal, not recoverable; callers must reset counters through the surrounding `tmp_pathbuf` lifecycle.
- The heap uses `HEAP_NO_SERIALIZE`, which is appropriate for TLS use but unsafe if buffer state leaks across threads.
- Allocation failures are fatal. This keeps call sites simple but makes path-heavy low-memory failures process-terminating.

## Test/build signals
- Build should verify `TP_NUM_C_BUFS`, `TP_NUM_W_BUFS`, and `_my_tls.locals.pathbufs` layout match the implementation.
- Tests should stress nested path conversion calls up to the configured buffer limits, wide/narrow allocation, per-thread isolation, and TLS cleanup without heap leaks.
