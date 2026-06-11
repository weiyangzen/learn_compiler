# Research: sources/lttng-ust/extras/abi/2.12/x86_64-pc-linux-gnu/liblttng-ust-libc-wrapper.so.0.xml

Source group: `group-007359-91a44ac4c69a`
Grouped report: `Docs/researches/groups/group-007359-91a44ac4c69a_research.md`

## `sources/lttng-ust/extras/abi/2.12/x86_64-pc-linux-gnu/liblttng-ust-libc-wrapper.so.0.xml`

This file is an ABI corpus for the `liblttng-ust-libc-wrapper.so.0` shared library on `elf-amd-x86_64`. Its purpose is to freeze the externally visible contract of the libc-wrapper library: exported symbols, required shared-library dependencies, and the concrete type/layout information tied to those exports. It is ABI/binary-tooling data rather than implementation logic.

Important exported symbols are the allocator interposition entry points `malloc`, `free`, `calloc`, `realloc`, `memalign`, and `posix_memalign`, plus `lttng_ust_malloc_wrapper_init`. The variable exports show this library also exposes LTTng tracepoint objects for each wrapped allocator call (`__tracepoint_lttng_ust_libc___malloc`, `___free`, `___calloc`, `___realloc`, `___memalign`, `___posix_memalign`) and the provider ref `__tracepoint_provider_lttng_ust_libc`. The ABI section ties these symbols back to source locations such as `liblttng-ust-libc-wrapper/lttng-ust-malloc.c` and `liblttng-ust-libc-wrapper/ust_libc.h`, which is useful for tracing binary surface back to implementation.

Dependencies are explicit in `<elf-needed>`: `liblttng-ust.so.0`, `liblttng-ust-tracepoint.so.0`, `librt.so.1`, `libdl.so.2`, `libnuma.so.1`, `liburcu-bp.so.6`, `liburcu-cds.so.6`, `libpthread.so.0`, `libc.so.6`, and the ELF loader. The visible type metadata shows tight coupling to LTTng tracepoint internals via `struct lttng_ust_tracepoint`, `struct lttng_ust_tracepoint_probe`, `struct lttng_ust_tracepoint_dlopen`, and `struct lttng_ust_tracepoint_destructors_syms`, including field sizes and offsets. That means not just symbol names but also data layout is part of the compatibility surface.

Integration-wise, this library sits at the boundary between libc allocation APIs and LTTng userspace tracing. The ABI file documents that the wrapper is expected to export standard allocator names while also registering/provider-linking tracepoint objects. Tooling can use this XML to detect ABI regressions across releases or architectures.

Risks are mostly ABI drift risks: changing any exported function signature, removing tracepoint globals, altering struct layout/size, or changing SONAME would break compatibility expectations captured here. Because allocator symbols are interposed standard libc names, initialization/order problems are also a likely operational sensitivity, especially around `lttng_ust_malloc_wrapper_init` and the `tracepoint_dlopen`/destructor support pointers shown in the ABI.

Study notes: treat this as a generated compatibility artifact and pair it with the referenced implementation locations when doing source review. The most relevant follow-up files, based only on this corpus, are `lttng-ust-malloc.c`, `ust_libc.h`, `include/lttng/tracepoint.h`, and `include/lttng/tracepoint-types.h`, since this XML shows those files define the callable surface and exported object layout.
