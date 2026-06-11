# Research: sources/lttng-ust/extras/abi/2.9/x86_64-pc-linux-gnu/liblttng-ust-pthread-wrapper.so.0.xml

Source group: `group-007367-1db6873f12d3`
Grouped report: `Docs/researches/groups/group-007367-1db6873f12d3_research.md`

## `sources/lttng-ust/extras/abi/2.9/x86_64-pc-linux-gnu/liblttng-ust-pthread-wrapper.so.0.xml`

- Purpose: ABI snapshot for the `liblttng-ust-pthread-wrapper.so.0` interposition library. Visible surface is narrowly focused on wrapping `pthread_mutex_lock`, `pthread_mutex_trylock`, and `pthread_mutex_unlock` and publishing LTTng UST tracepoints around those calls.
- Important symbols/configuration: exported functions are exactly `pthread_mutex_lock`, `pthread_mutex_trylock`, and `pthread_mutex_unlock`. Exported tracepoint objects are `__tracepoint_lttng_ust_pthread___pthread_mutex_lock_req`, `..._lock_acq`, `..._trylock`, and `..._unlock`, plus provider ref `__tracepoint_provider_lttng_ust_pthread`. `__tracepoints__disable_destructors` is weak, so destructor behavior is part of the runtime contract.
- Dependencies: links against `liblttng-ust.so.0`, `liblttng-ust-tracepoint.so.0`, `librt`, `libdl`, `liburcu-bp`, `liburcu-cds`, `libpthread`, and `libc`. The dependency set shows this wrapper is not standalone; it relies on the core tracepoint runtime and userspace RCU.
- Integration role: `abi-instr` points at `lttng-ust-pthread.c` in `liblttng-ust-libc-wrapper`, with tracepoint declarations coming from `ust_pthread.h`. The wrapper participates in LTTng’s provider model through exported `lttng_ust_tracepoint` objects and the shared `tracepoint_dlopen` registration mechanism from `tracepoint.h`.
- ABI-relevant types: the dump includes full layouts for `lttng_ust_tracepoint`, `lttng_ust_tracepoint_probe`, and `lttng_ust_tracepoint_dlopen`, plus glibc’s `pthread_mutex_t` union and `__pthread_mutex_s` layout. The exported wrapper signature itself only takes `pthread_mutex_t *`, but the manifest captures that this build is tied to the x86_64 glibc mutex representation.
- Risks: interposition libraries are ABI-sensitive twice over: libc symbol resolution must keep working, and the embedded tracepoint objects must stay layout-compatible with `liblttng-ust-tracepoint`. The visible dependence on glibc internal pthread type layout is a portability risk across libc variants or ABI generations. The weak destructor control symbol is another compatibility edge if loader/destructor sequencing changes.
- Study notes: symbol sizes show each tracepoint object is a 56-byte `lttng_ust_tracepoint`. Function declarations are sourced at lines 36, 65, and 92 of `lttng-ust-pthread.c`, useful anchors if the actual implementation is inspected later.
