# Research: sources/lttng-ust/extras/abi/2.9/x86_64-pc-linux-gnu/liblttng-ust-libc-wrapper.so.0.xml

Source group: `group-007366-01fca324ea9d`
Grouped report: `Docs/researches/groups/group-007366-01fca324ea9d_research.md`

## `sources/lttng-ust/extras/abi/2.9/x86_64-pc-linux-gnu/liblttng-ust-libc-wrapper.so.0.xml`

This is an ABI description for the `liblttng-ust-libc-wrapper.so.0` shared object on `elf-amd-x86_64`. Its purpose is to freeze the exported surface of the malloc/libc wrapper layer: the library overrides allocation APIs (`malloc`, `free`, `calloc`, `realloc`, `memalign`, `posix_memalign`) and exposes LTTng tracepoint metadata objects associated with those hooks. The `abi-instr` block also ties symbols back to source locations, mainly `liblttng-ust-libc-wrapper/lttng-ust-malloc.c`, `ust_libc.h`, and LTTng tracepoint headers.

Important exported symbols are:
- Functions: the six libc allocation entry points plus `lttng_ust_malloc_wrapper_init`.
- Variables: `__tracepoint_lttng_ust_libc___{malloc,free,calloc,realloc,memalign,posix_memalign}`, provider ref `__tracepoint_provider_lttng_ust_libc`, and weak `__tracepoints__disable_destructors`.
- ABI-relevant structs: `lttng_ust_tracepoint`, `lttng_ust_tracepoint_probe`, and `lttng_ust_tracepoint_dlopen`. Their exact field layout, sizes, and offsets are recorded, so consumer compatibility depends on those staying stable.

Dependencies show this wrapper sits directly in the LTTng userspace tracing stack: `liblttng-ust.so.0`, `liblttng-ust-tracepoint.so.0`, `liburcu-bp.so.6`, `liburcu-cds.so.6`, plus `librt`, `libdl`, `libpthread`, and `libc`. The `tracepoint_dlopen` structure indicates runtime registration and lookup behavior is part of the ABI surface, including function pointers for tracepoint registration/unregistration and URCU read-side helpers.

Integration role: this file is build/tooling metadata for ABI comparison, packaging, or compatibility regression checks rather than runtime logic. It captures both symbol presence and C type layout, so it is useful for detecting breaking changes in wrapper exports or tracepoint object layout across releases/architectures.

Risks and study notes:
- Because the library interposes allocator functions, even small signature or symbol-visibility changes are high risk for preload/interposition behavior.
- The tracepoint objects are exported as global data symbols of fixed size (`56` bytes here via `lttng_ust_tracepoint`), so struct layout drift would be ABI-breaking.
- `__tracepoints__disable_destructors` is weak; that suggests optional linkage behavior and is worth checking when studying startup/shutdown ordering.
- `memalign` is exported alongside `posix_memalign`; both remain ABI commitments in this version even if some environments treat them differently.
- If comparing versions, the highest-signal checks are: exported symbol set, `soname`, dependent shared libraries, and recorded struct/member layout.
