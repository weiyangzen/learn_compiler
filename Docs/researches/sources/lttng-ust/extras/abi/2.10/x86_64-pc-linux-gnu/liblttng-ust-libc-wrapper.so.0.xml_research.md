# Research: sources/lttng-ust/extras/abi/2.10/x86_64-pc-linux-gnu/liblttng-ust-libc-wrapper.so.0.xml

Source group: `group-007353-cee8c8dab411`
Grouped report: `Docs/researches/groups/group-007353-cee8c8dab411_research.md`

## `sources/lttng-ust/extras/abi/2.10/x86_64-pc-linux-gnu/liblttng-ust-libc-wrapper.so.0.xml`

Purpose: ABI dump for the x86_64 `liblttng-ust-libc-wrapper.so.0` shared object. It documents the exported ELF surface and type layout for the malloc-family wrapper library used by LTTng-UST, rather than implementing logic itself.

Important symbols/configuration:
- Exported function symbols are the libc allocation hooks: `malloc`, `free`, `calloc`, `realloc`, `memalign`, `posix_memalign`, plus explicit initializer `lttng_ust_malloc_wrapper_init`.
- Exported variable symbols are LTTng tracepoint objects for each wrapped allocator call: `__tracepoint_lttng_ust_libc___malloc`, `___free`, `___calloc`, `___realloc`, `___memalign`, `___posix_memalign`, plus provider marker `__tracepoint_provider_lttng_ust_libc`.
- Weak symbol `__tracepoints__disable_destructors` suggests runtime control over tracepoint destructor behavior and must remain ABI-compatible if consumers probe for it.
- `abi-instr` ties symbols back to source locations such as `liblttng-ust-libc-wrapper/lttng-ust-malloc.c` and `ust_libc.h`, and records 64-bit ELF/C99 assumptions for this build target.

Dependencies:
- Direct ELF dependencies are `liblttng-ust.so.0`, `liblttng-ust-tracepoint.so.0`, `librt.so.1`, `libdl.so.2`, `liburcu-bp.so.6`, `liburcu-cds.so.6`, `libpthread.so.0`, `libc.so.6`, and the dynamic loader.
- Type metadata shows coupling to LTTng tracepoint internals via `lttng_ust_tracepoint`, `lttng_ust_tracepoint_probe`, and `lttng_ust_tracepoint_dlopen` from LTTng headers.
- The presence of `rcu_*` function pointers in `lttng_ust_tracepoint_dlopen` shows dependence on userspace RCU behavior and dynamic registration paths.

Integration role:
- This library appears to interpose allocator APIs and emit LTTng tracepoints around them.
- The ABI dump is likely used for compatibility checks across releases/distributions, especially because allocator interposition and tracepoint registration are both sensitive to symbol, type, and layout drift.
- Source line references show the wrapped entry points are implemented in `lttng-ust-malloc.c`, while the emitted tracepoints are declared in `ust_libc.h`.

Risks:
- ABI break risk is high if any exported function signature, tracepoint object name, or struct layout changes; tooling or preload-based consumers may depend on exact symbol identity.
- Tracepoint and provider structs encode fixed sizes (`56`-byte tracepoint objects, `448`-bit `lttng_ust_tracepoint`, etc.); cross-version mismatches would be hard failures for binary consumers.
- Because this wraps core allocation functions, initialization/reentrancy issues are plausible, but the XML alone does not expose implementation safeguards.

Study notes:
- Read this as a generated contract, not hand-authored code.
- The most useful anchors for further study are the source paths embedded here: `liblttng-ust-libc-wrapper/lttng-ust-malloc.c`, `liblttng-ust-libc-wrapper/ust_libc.h`, `../include/lttng/tracepoint.h`, and `../include/lttng/tracepoint-types.h`.
- For binary-tooling work, prioritize symbol set stability, SONAME/dependency set, and the tracepoint-related type layouts captured in this corpus.
