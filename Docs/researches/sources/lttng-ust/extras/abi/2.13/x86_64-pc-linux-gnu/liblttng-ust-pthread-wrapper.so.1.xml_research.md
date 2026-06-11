# Research: sources/lttng-ust/extras/abi/2.13/x86_64-pc-linux-gnu/liblttng-ust-pthread-wrapper.so.1.xml

Source group: `group-007364-5271fcc8227c`
Grouped report: `Docs/researches/groups/group-007364-5271fcc8227c_research.md`

## `sources/lttng-ust/extras/abi/2.13/x86_64-pc-linux-gnu/liblttng-ust-pthread-wrapper.so.1.xml`
- Purpose: ABI snapshot for the pthread wrapper shared object on `elf-amd-x86_64`; it exposes interposition-style wrappers for `pthread_mutex_lock`, `pthread_mutex_trylock`, and `pthread_mutex_unlock`.
- Important symbols/config: only three exported functions are defined, all matching libc pthread names/signatures. The ABI also exposes tracepoint metadata globals from `ust_pthread.h`, including `lttng_ust_tracepoint_lttng_ust_pthread___pthread_mutex_lock_req`, `..._lock_acq`, `..._trylock`, `..._unlock`, plus provider/probe descriptor globals.
- Dependencies: hard-linked against `liblttng-ust.so.1`, `liblttng-ust-tracepoint.so.1`, `liblttng-ust-common.so.1`, and standard runtime pieces (`librt`, `libdl`, `libnuma`, `libpthread`, `libc`, loader). The visible type graph pulls in `tracepoint.h`, `tracepoint-types.h`, and `ust-events.h`.
- Integration role: this library is the mutex-event instrumentation shim between application pthread calls and the broader UST tracepoint registration/runtime stack. The `lttng_ust_tracepoint_dlopen` and destructor-syms structs show it relies on the common tracepoint module registration and RCU hooks exported by the tracepoint runtime.
- Risks: ABI compatibility is sensitive to exact exported symbol names because it wraps canonical pthread APIs. The XML also records glibc’s concrete `pthread_mutex_t` layout (`40` bytes on this target), so ABI diffs can become noisy across libc versions even when the wrapper’s practical call ABI is unchanged. Interposition wrappers also carry recursion/perf risk if tracing paths ever re-enter pthread locking.
- Study notes: `struct_size` fields appear throughout the public structs, suggesting forward/backward extensibility conventions. The event metadata chain is `tracepoint -> probe_desc -> event_desc -> tracepoint_class -> event_field/type`, which is the core schema worth following in the source tree.
