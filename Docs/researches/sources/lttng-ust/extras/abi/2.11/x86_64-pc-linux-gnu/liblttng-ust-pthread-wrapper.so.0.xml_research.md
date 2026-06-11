# Research: sources/lttng-ust/extras/abi/2.11/x86_64-pc-linux-gnu/liblttng-ust-pthread-wrapper.so.0.xml

Source group: `group-007357-48478fd819df`
Grouped report: `Docs/researches/groups/group-007357-48478fd819df_research.md`

## `sources/lttng-ust/extras/abi/2.11/x86_64-pc-linux-gnu/liblttng-ust-pthread-wrapper.so.0.xml`

Purpose: ABI snapshot for the `liblttng-ust-pthread-wrapper.so.0` wrapper built from `liblttng-ust-libc-wrapper/lttng-ust-pthread.c`. The visible API is an interposition layer over `pthread_mutex_lock`, `pthread_mutex_trylock`, and `pthread_mutex_unlock`, plus exported tracepoint/provider objects from `ust_pthread.h`.

Important symbols/configuration: exported functions are exactly `pthread_mutex_lock`, `pthread_mutex_trylock`, and `pthread_mutex_unlock`. Exported variables are `__tracepoint_lttng_ust_pthread___pthread_mutex_lock_req`, `..._lock_acq`, `..._trylock`, `..._unlock`, and `__tracepoint_provider_lttng_ust_pthread`. The ABI includes the full x86_64 glibc layout for `pthread_mutex_t` as a 40-byte union over `__pthread_mutex_s`, so this XML is architecture- and libc-layout-sensitive.

Dependencies: hard links to `liblttng-ust.so.0`, `liblttng-ust-tracepoint.so.0`, `liburcu-bp.so.6`, `liburcu-cds.so.6`, `libpthread.so.0`, `libc.so.6`, plus `librt`, `libdl`, `libnuma`, and the ELF loader. The visible `tracepoint_dlopen` and `tracepoint_destructors_syms` globals show direct coupling to the shared tracepoint registration/destructor machinery in `tracepoint.h`.

Integration role: this library sits between application pthread mutex calls and the tracing runtime, emitting tracepoints around mutex operations while preserving the public pthread ABI. The split between `...lock_req` and `...lock_acq` suggests separate “request” and “acquired” events for blocking lock paths.

Risks: interposing core pthread functions is fragile around recursion, deadlock, symbol-resolution order, and loader-time behavior. The embedded `pthread_mutex_t` layout means ABI snapshots are not portable across architectures/libc variants. Visible coverage is narrow: only mutex lock/trylock/unlock are wrapped here.

Study notes: focus on `lttng_ust_tracepoint`, `lttng_ust_tracepoint_dlopen`, and `lttng_ust_tracepoint_destructors_syms`, since those are the stable glue types repeated across libraries. The source references worth correlating are `lttng-ust-pthread.c` lines 36/65/92 and `ust_pthread.h` lines 35/42/50/58.
