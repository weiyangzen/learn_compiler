# Research: sources/lttng-ust/extras/abi/2.9/x86_64-pc-linux-gnu/liblttng-ust.so.0.xml

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/lttng-ust/extras/abi/2.9/x86_64-pc-linux-gnu/liblttng-ust.so.0.xml`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/lttng-ust/extras/abi/2.9/x86_64-pc-linux-gnu/liblttng-ust.so.0.xml/chunk-7d2aa5d807af-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/lttng-ust/extras/abi/2.9/x86_64-pc-linux-gnu/liblttng-ust.so.0.xml/chunk-7d2aa5d807af-00002-of-00003_research.md` |
| 3 | 524288-560359 | `Docs/researches/chunks/sources/lttng-ust/extras/abi/2.9/x86_64-pc-linux-gnu/liblttng-ust.so.0.xml/chunk-7d2aa5d807af-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-7d2aa5d807af-00001-of-00003`

## `sources/lttng-ust/extras/abi/2.9/x86_64-pc-linux-gnu/liblttng-ust.so.0.xml`

**Purpose:** XML ABI corpus for `liblttng-ust.so.0` on `elf-amd-x86_64`, likely used as a binary compatibility baseline. It records ELF dependencies, exported function/object/TLS symbols, and DWARF-derived C type/function declarations. This chunk is partial and stops inside `lttng-context-provider.c`.

**Configuration and dependencies:** The corpus declares 64-bit C99 ABI data. ELF dependencies include `liblttng-ust-tracepoint.so.0`, `librt`, `libdl`, `liburcu-bp`, `liburcu-cds`, `libpthread`, `libc`, and the x86-64 dynamic loader. Toolchain/system headers are embedded in type provenance, including GCC 10.2.0 and glibc paths.

**Important exported symbols:** The visible symbol table exposes many implementation-level entry points: safe stdio/snprintf helpers (`ust_safe_snprintf`, `ust_safe_vsnprintf`, `ust_safe_vfprintf`, `ust_safe_fflush`, `ust_safe_mbrtowc`), Unix socket communication (`ustcomm_*`), fd tracking (`lttng_ust_*fd_tracker*`, safe close helpers), session/channel/event control (`lttng_session_*`, `lttng_channel_*`, `lttng_enabler_*`), context APIs (`lttng_add_*_to_ctx`, `lttng_context_*`), probe registration/listing (`lttng_probe_register`, `ltt_probe_register`, list iterators), ring buffer APIs, trace clock overrides, ELF metadata helpers, and lifecycle/fork hooks (`lttng_ust_init`, `lttng_ust_exit`, `ust_before_fork`, `ust_after_fork_*`).

**Important data ABI:** Exported variables include tracepoint provider objects, tracepoint descriptors, `global_apps`, `local_apps`, `ust_loglevel`, `lttng_ust_loaded` weak object, callback tables, trace clock/getcpu pointers, `dl_state_table`, `dt_var_fields`, and TLS `lib_ring_buffer_nesting`. Their sizes are ABI-relevant.

**Key visible type layouts:** The corpus records layouts for LTTng protocol and runtime structs including `lttng_session`, `lttng_channel`, `lttng_channel_ops`, `lttng_ctx`, `lttng_ctx_field`, `lttng_event_field`, `lttng_type`, enum descriptors, `ustcomm_ust_msg`, `ustcomm_ust_reply`, `lttng_ust_channel`, `lttng_ust_stream`, `lttng_ust_event`, `lttng_ust_context`, `lttng_ust_tracepoint_iter`, `lttng_ust_objd_ops`, `lttng_probe_desc`, and tracepoint/field list entries. It also captures local safe-stdio structs such as `__lttng_ust_sFILE`.

**Integration role:** This file connects source-level headers and implementation units to the binary ABI. It is useful for detecting changes in exported symbol sets, struct sizes, field offsets, enum values, function signatures, weak/global binding, TLS objects, and protocol message layouts used between UST applications and session daemons.

**Risks:** Many internal-looking symbols have default global visibility, so accidental changes may appear as ABI breaks. Captured glibc/GCC type details and absolute include paths can make comparisons environment-sensitive. Socket/protocol structs contain fixed padding and flexible arrays; size or offset changes can break IPC compatibility. Weak symbols such as `lttng_ust_loaded`, `lttng_ust_malloc_wrapper_init`, and `__tracepoints__disable_destructors` need special care in ABI comparison. Bitfield-like offsets appear as unusual bit offsets, so reviewers should avoid simplifying layout assumptions.

**Study notes:** Treat this as generated ABI evidence, not implementation source. Start by comparing `elf-needed`, exported symbols, and public header-derived structs before examining helper/internal units. For this chunk, the most ABI-sensitive visible areas are UST communication messages, session/channel/context layouts, tracepoint/probe registration structures, and fd/socket helper signatures.

### Chunk 2: `chunk-7d2aa5d807af-00002-of-00003`

## `sources/lttng-ust/extras/abi/2.9/x86_64-pc-linux-gnu/liblttng-ust.so.0.xml`

**Purpose:** Partial ABI description for `liblttng-ust.so.0` on 64-bit x86_64 Linux. This chunk records exported C symbols, struct/union/enum layouts, typedefs, pointer types, and source locations across `liblttng-ust` and `libringbuffer`. It is ABI/binary-tooling data, likely intended for compatibility comparison.

**Important symbols/configuration:**
- Context APIs: `lttng_context_init/exit`, `lttng_append_context`, `lttng_context_add_rcu`, `lttng_remove_context_field`, `lttng_destroy_context`, `lttng_session_context_init`, app context provider registration, and built-in context add/reset/fixup APIs for `vtid`, `vpid`, `pthread_id`, `procname`, `ip`, `cpu_id`, and perf counters.
- Session/channel/enabler APIs: `_lttng_get_sessions`, `lttng_session_create/destroy/enable/disable/statedump/active`, `lttng_channel_enable/disable`, `lttng_enabler_create/enable/disable`, and attach APIs for context, bytecode, and exclusions.
- Filtering ABI: `filter_op` enum enumerates bytecode operations through `NR_FILTER_OPS = 74`; validator/specializer/interpreter exports include `lttng_filter_validate_bytecode`, `lttng_filter_specialize_bytecode`, `lttng_filter_interpret_bytecode`, `lttng_filter_false`, and bytecode runtime/free/link helpers.
- ELF/statedump APIs: `lttng_ust_elf_create/destroy`, `is_pic`, `get_memsz`, `get_build_id`, `get_debug_link`; statedump exports include `do_lttng_ust_statedump`, `lttng_ust_dl_update`, init/destroy, and tracepoint variables for load/unload/build-id/debug-link/start/end.
- Ring buffer/client ABI: transport registry functions, ring buffer client callback structs, client callback globals for metadata/discard/overwrite and RT variants, init/exit functions, backend creation/reset/free/read/address helpers.
- Override hooks: trace clock callbacks via `lttng_ust_trace_clock_set_*`, `lttng_ust_enable_trace_clock_override`, `lttng_ust_clock_init`; CPU override via `lttng_ust_getcpu_override` and `lttng_ust_getcpu_init`.
- Convenience tracing exports: `_lttng_ust_tracef` and many `_lttng_ust_tracelog_TRACE_*` variadic functions.

**Key layouts visible:**
- `lttng_ust_lib_ring_buffer_ctx`: 960 bits, carries channel, shm handle, sizes/alignment, CPU, buffer pointer, offsets, timestamp, flags, context length, IP, private data, and backend pages.
- `lttng_ctx`: 320 bits; field pointer, counts, largest alignment, padding.
- `lttng_ctx_field`: large callback-bearing context field with `get_size`, `record`, `get_value`, optional perf counter union, destroy callback, and field name.
- `lttng_channel`, `lttng_session`, `lttng_event`, `lttng_enabler`: core tracing object layouts, with list/hash nodes, context pointers, enabled/state flags, event parameters, bytecode/exclusion lists, and session ownership/statedump state.
- Shared-memory/ring-buffer types: `lttng_ust_shm_handle`, `shm_object_table`, `shm_object`, `shm_ref`, `channel_backend`, `lttng_ust_lib_ring_buffer_backend`, `commit_counters_hot/cold`, `lttng_crash_abi`.
- `lttng_ust_lib_ring_buffer_config`: mode/config enums for allocation, sync, overwrite/discard, output, backend, oops consistency, IPI barrier, wakeup mode, clock bits, callback table, client type, and padding.
- ELF helper structs normalize ELF header/section metadata into fixed-width fields independent of native ELF structs.

**Dependencies:**
- LTTng UST headers: `ust-events.h`, `ust-abi.h`, `ust-elf.h`, `ringbuffer-config.h`, tracepoint provider headers.
- Ring buffer internals: `shm_types.h`, `shm_internal.h`, `backend_types.h`, `frontend_types.h`, `vatomic.h`, `getcpu.h`.
- Userspace RCU-style list/hash types appear as `cds_list_head`, `cds_hlist_node`, and hash table members.
- Linux/perf ABI dependencies are visible through `perf_event_attr`, `__u32`, `__u64`, `__s32`.
- Standard system typedefs appear for `size_t`, `ssize_t`, `off_t`, `timer_t`, fixed-width integer types.

**Integration role:**
- This XML chunk ties exported library symbols back to source files and exact C type layouts, making it central to ABI regression checks.
- The visible APIs form the runtime spine of LTTng UST: contexts attach metadata to events, sessions/channels/enablers control tracing, filters decide event acceptance, ring buffers store event data, statedump/ELF helpers describe loaded binaries, and clock/getcpu overrides let applications customize platform-specific behavior.

**Risks and compatibility notes:**
- Many structs expose concrete sizes, offsets, padding, function pointer signatures, and global variables; changing any field order, enum value, callback signature, or exported symbol can be ABI-visible.
- Flexible arrays such as `objects[]`, `data[]`, names arrays, and ring-buffer arrays require careful size/allocation handling in source code.
- Variadic exports like `_lttng_ust_tracef` and `_lttng_ust_tracelog_TRACE_*` are ABI-sensitive despite weak type checking at call sites.
- Several bitfield-like offsets are shown as small offsets such as `31`, `30`, etc.; these should be treated as ABI-tool representation details and reviewed carefully before comparing manually.
- Repeated struct declarations with different `type-id`s occur per compilation unit; equivalence should be based on names/layouts and referenced declarations, not raw type-id reuse.

**Study notes:**
- Read this file as generated ABI metadata, not as implementation logic.
- The highest-value map is: context/session/event APIs in `liblttng-ust`, filter bytecode pipeline, ELF/statedump helpers, then `libringbuffer` backend/frontend storage APIs.
- When studying ABI stability, focus first on exported `function-decl` and `var-decl` entries with `elf-symbol-id`, then on the layouts of structs they expose through parameters, globals, and callback tables.

### Chunk 3: `chunk-7d2aa5d807af-00003-of-00003`

## `sources/lttng-ust/extras/abi/2.9/x86_64-pc-linux-gnu/liblttng-ust.so.0.xml`

**Purpose:** Partial ABI corpus XML for `liblttng-ust.so.0` on `x86_64-pc-linux-gnu`. This chunk records exported variables, enums, struct layout fragments, pointer typedefs, and function signatures for ring buffer frontend, shared-memory handling, and CPU-count support.

**Important symbols/configuration:**
- `lttng_ust_lib_ring_buffer_ctx` layout tail is visible, including offsets for `pre_offset`, `tsc`, `rflags`, `ctx_len`, `ip`, `priv2`, `padding2`, and `backend_pages`.
- `enum switch_mode` exposes `SWITCH_ACTIVE = 0` and `SWITCH_FLUSH = 1`.
- Exported globals include `lttng_crash_magic_xor`, `lib_ring_buffer_nesting`, and `__num_possible_cpus`.
- Ring buffer frontend API includes channel lifecycle, stream FD management, read/open/release, snapshot, consumer movement, subbuffer get/put, slow reserve/switch/deliver paths, and TLS/signal initialization.
- Shared-memory API includes object table creation/allocation/append/destruction plus `zalloc_shm` and `align_shm`.
- CPU support includes `_get_num_possible_cpus()`.

**Dependencies and referenced types:**
- Heavily depends on ring buffer types: `lttng_ust_lib_ring_buffer`, `lttng_ust_lib_ring_buffer_config`, `channel`, `channel_backend`, and `lttng_ust_lib_ring_buffer_backend_pages`.
- Shared memory integration uses `lttng_ust_shm_handle`, `shm_object`, `shm_object_table`, `shm_ref`, and `shm_object_type`.
- ABI-relevant scalar types include `size_t`, `uint32_t`, `uint64_t`, `unsigned long int`, pointers, and file descriptors represented as `int`.

**Integration role:**
- This XML is ABI metadata rather than executable source. It likely supports ABI comparison, compatibility tracking, or binary interface validation for LTTng-UST 2.9.
- The visible exported functions form the lower-level ring buffer and shared-memory interface used by tracing channels and consumers.
- The `channel_create` / `channel_destroy` / `channel_get_ring_buffer` path connects channel setup to per-stream ring buffers and shared-memory mappings.

**Risks:**
- Struct member offsets and exported signatures are ABI-sensitive; changing field order, size, alignment, enum values, return types, or parameter types would affect compatibility.
- Functions expose low-level ownership-sensitive resources: shared-memory mappings, wakeup/wait FDs, stream FDs, and consumer state.
- The slow-path ring buffer functions suggest concurrency-sensitive code paths around reservation, delivery, flushing, and timestamp handling.
- Globals such as `lib_ring_buffer_nesting` and `__num_possible_cpus` are exported ABI state; changes to visibility or type would be observable.

**Study notes:**
- Treat this file as a generated ABI contract: source locations in `filepath`/`line` point back to implementation headers and C files.
- For compatibility review, prioritize `elf-symbol-id`, function signatures, enum values, and class/member layout offsets.
- The chunk is only the tail of the XML corpus, so earlier type definitions are referenced by `type-id-*` but not visible here.
