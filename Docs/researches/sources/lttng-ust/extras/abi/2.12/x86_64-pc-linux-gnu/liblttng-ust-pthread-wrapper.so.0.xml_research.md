# Research: sources/lttng-ust/extras/abi/2.12/x86_64-pc-linux-gnu/liblttng-ust-pthread-wrapper.so.0.xml

Source group: `group-007360-6ac1a321c039`
Grouped report: `Docs/researches/groups/group-007360-6ac1a321c039_research.md`

## `sources/lttng-ust/extras/abi/2.12/x86_64-pc-linux-gnu/liblttng-ust-pthread-wrapper.so.0.xml`

This ABI corpus describes the x86_64 ELF surface of the LTTng UST pthread wrapper library. Its visible purpose is `pthread` mutex interposition: it exports `pthread_mutex_lock`, `pthread_mutex_trylock`, and `pthread_mutex_unlock`, plus provider tracepoint objects for `lttng_ust_pthread` events (`__pthread_mutex_lock_req`, `__pthread_mutex_lock_acq`, `__pthread_mutex_trylock`, `__pthread_mutex_unlock`).

Important visible symbols/configuration:
- Soname is `liblttng-ust-pthread-wrapper.so.0`; source path is `lttng-ust-pthread.c` under `liblttng-ust-libc-wrapper`.
- It reuses the common LTTng UST tracepoint ABI types: `lttng_ust_tracepoint`, `lttng_ust_tracepoint_probe`, `lttng_ust_tracepoint_dlopen`, and `lttng_ust_tracepoint_destructors_syms`.
- The provider reference symbol `__tracepoint_provider_lttng_ust_pthread` is exported as a global `int`.

Dependencies and integration role:
- Depends on `liblttng-ust.so.0`, `liblttng-ust-tracepoint.so.0`, `libpthread.so.0`, `liburcu-*`, `libnuma`, `libdl`, `librt`, and `libc`.
- This positions it as an instrumentation layer on top of the core LTTng tracepoint runtime, with direct integration into pthread mutex calls.

Risks and study notes:
- The ABI exposes `pthread_mutex_t` as the glibc union/struct layout (`__pthread_mutex_s`); that makes layout assumptions architecture/libc-specific and worth checking when comparing ABI across platforms or libc versions.
- Because the exported names are the canonical `pthread_mutex_*` symbols, interposition/load-order behavior is a likely compatibility risk area.
- For follow-up study, inspect `liblttng-ust-libc-wrapper/lttng-ust-pthread.c` and `ust_pthread.h` together: the XML shows only the wrapper entry points and tracepoint objects, not the call sequencing around lock request/acquire/unlock.
