# Research: sources/lttng-ust/extras/abi/2.11/x86_64-pc-linux-gnu/liblttng-ust-libc-wrapper.so.0.xml

Source group: `group-007356-4c57250d9452`
Grouped report: `Docs/researches/groups/group-007356-4c57250d9452_research.md`

## `sources/lttng-ust/extras/abi/2.11/x86_64-pc-linux-gnu/liblttng-ust-libc-wrapper.so.0.xml`

This file is an ABI description for the shared object `liblttng-ust-libc-wrapper.so.0` on `elf-amd-x86_64`. It records the exported ELF surface plus the type graph behind that surface, pointing back to source locations such as `lttng-ust-malloc.c`, `ust_libc.h`, and LTTng tracepoint headers. It is useful as binary-interface documentation rather than implementation logic.

Important symbols/configuration:
- Exported function symbols are allocator wrappers: `malloc`, `free`, `calloc`, `realloc`, `memalign`, `posix_memalign`, plus `lttng_ust_malloc_wrapper_init`.
- Exported variable symbols are LTTng tracepoint objects: `__tracepoint_lttng_ust_libc___malloc`, `__free`, `__calloc`, `__realloc`, `__memalign`, `__posix_memalign`, and provider marker `__tracepoint_provider_lttng_ust_libc`.
- The ABI model includes key public structs:
  - `lttng_ust_tracepoint` with fields `name`, `state`, `probes`, `tracepoint_provider_ref`, `signature`, and fixed `padding[16]`.
  - `lttng_ust_tracepoint_probe` with `func` and `data`.
  - `lttng_ust_tracepoint_dlopen` and `lttng_ust_tracepoint_destructors_syms`, which expose dynamic registration/destructor coordination hooks.
- Function declarations pin exact signatures and parameter types, e.g. `malloc(size_t) -> void*`, `posix_memalign(void**, size_t, size_t) -> int`.

Dependencies:
- Direct ELF dependencies are `liblttng-ust.so.0`, `liblttng-ust-tracepoint.so.0`, `librt.so.1`, `libdl.so.2`, `libnuma.so.1`, `liburcu-bp.so.6`, `liburcu-cds.so.6`, `libpthread.so.0`, `libc.so.6`, and the x86-64 dynamic loader.
- Type references tie the ABI to LTTng UST public headers and the host libc ABI (`stdlib.h`, `stddef.h`).

Integration role:
- This shared object sits at the boundary between libc allocation APIs and LTTng UST tracing.
- The exported tracepoint variables indicate that allocation calls are represented as traceable events, while `lttng_ust_malloc_wrapper_init` is the explicit initialization entrypoint for the wrapper.
- As an ABI corpus, this file supports compatibility checks across releases and architectures.

Risks:
- This ABI is architecture- and version-specific; struct sizes, offsets, and padding are locked to x86_64 and matter for compatibility tooling.
- Interposing core allocation functions is fragile: any signature drift or symbol visibility mistake would be a breaking ABI change.
- The public tracepoint struct layouts expose low-level internals; changing field order, width, or padding would affect consumers and ABI validation.
- Dependency churn in `liburcu`, `libnuma`, or LTTng libraries can indirectly affect runtime compatibility even if this XML stays unchanged.

Study notes:
- Treat this as a binary contract map, not executable behavior.
- Start from the exported allocator symbols and tracepoint globals, then follow the referenced source/header paths for semantics.
- The most compatibility-sensitive details here are symbol names, function signatures, struct field offsets, and object sizes (`56` bytes for each tracepoint object, `4` bytes for the provider marker).
