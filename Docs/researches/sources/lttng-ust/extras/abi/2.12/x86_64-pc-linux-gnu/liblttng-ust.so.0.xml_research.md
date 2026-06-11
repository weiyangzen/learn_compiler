# Research: sources/lttng-ust/extras/abi/2.12/x86_64-pc-linux-gnu/liblttng-ust.so.0.xml

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/lttng-ust/extras/abi/2.12/x86_64-pc-linux-gnu/liblttng-ust.so.0.xml`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/lttng-ust/extras/abi/2.12/x86_64-pc-linux-gnu/liblttng-ust.so.0.xml/chunk-3152f62856b2-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/lttng-ust/extras/abi/2.12/x86_64-pc-linux-gnu/liblttng-ust.so.0.xml/chunk-3152f62856b2-00002-of-00003_research.md` |
| 3 | 524288-600395 | `Docs/researches/chunks/sources/lttng-ust/extras/abi/2.12/x86_64-pc-linux-gnu/liblttng-ust.so.0.xml/chunk-3152f62856b2-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-3152f62856b2-00001-of-00003`

## `sources/lttng-ust/extras/abi/2.12/x86_64-pc-linux-gnu/liblttng-ust.so.0.xml`

This chunk is the start of an ABI corpus for `liblttng-ust.so.0` on `elf-amd-x86_64`. It records ELF dependencies, exported function/object symbols, and type/function declarations recovered from compilation units. The visible data is ABI/binary-tooling source, not hand-written implementation.

Important configuration and dependencies:
- SONAME: `liblttng-ust.so.0`.
- Architecture/address size: x86_64, 64-bit.
- Needed ELF libraries: `liblttng-ust-tracepoint.so.0`, `librt.so.1`, `libdl.so.2`, `libnuma.so.1`, `liburcu-bp.so.6`, `liburcu-cds.so.6`, `libpthread.so.0`, `libc.so.6`, and the x86_64 dynamic loader.
- Captured source paths include `snprintf/*`, `liblttng-ust-comm/lttng-ust-comm.c`, `liblttng-ust-comm/lttng-ust-fd-tracker.c`, `liblttng-ust/lttng-ust-comm.c`, `liblttng-ust/lttng-ust-abi.c`, and the start of `liblttng-ust/lttng-probes.c`.
- Host ABI details leak into the corpus through glibc and GCC headers, including `/usr/include/*` and GCC `10.2.0` builtin typedef paths.

Important visible symbols:
- Signal-safe formatting helpers: `ust_safe_snprintf`, `ust_safe_vsnprintf`, `ust_safe_vfprintf`, `ust_safe_fflush`, `ust_safe_mbrtowc`, plus internal stdio-like exports `__sflush`, `__sfvwrite`, `__swsetup`.
- Communication API exports: `ustcomm_connect_unix_sock`, `ustcomm_create_unix_sock`, `ustcomm_accept_unix_sock`, `ustcomm_send_unix_sock`, `ustcomm_recv_unix_sock`, FD passing helpers, app command/reply helpers, channel/stream receive helpers, and registration helpers for events, enums, and channels.
- FD tracker exports: `lttng_ust_init_fd_tracker`, lock/unlock, add/delete tracked FDs, safe close/fclose/closefrom helpers.
- Core UST lifecycle and synchronization exports: `lttng_ust_init`, `lttng_ust_exit`, `lttng_ust_fixup_tls`, `ust_lock`, `ust_unlock`, `ust_before_fork`, `ust_after_fork_parent`, `ust_after_fork_child`, namespace/setuid/setgid post-hooks.
- ABI object descriptor functions: `objd_ops`, `lttng_ust_objd_unref`, `lttng_ust_obj_get_name`, `lttng_ust_objd_table_owner_cleanup`, `lttng_abi_create_root_handle`, `lttng_ust_abi_exit`.
- Trace/probe/session/ring-buffer families are exported in the ELF symbol table, including channel creation/destruction, ring-buffer operations, context add/reset functions, enabler/filter bytecode operations, probe registration, session lifecycle, transport registration, statedump, and trace clock override callbacks.
- Weak/default-visible symbols include `lttng_ust_malloc_wrapper_init` and variable `lttng_ust_loaded`.

Important visible types and ABI structures:
- Custom stdio model: `LTTNG_UST_LFILE`, `__lttng_ust_sFILE`, `__lttng_ust_sbuf`, `__lttng_ust_suio`, `__lttng_ust_siov`.
- Communication protocol structs: `ustcomm_ust_msg`, `ustcomm_ust_reply`, with large tagged unions for channel, stream, event, context, version, tracepoint, filter, and exclusion payloads.
- UST event model: `lttng_session`, `lttng_channel`, `lttng_channel_ops`, `lttng_ctx`, `lttng_ctx_field`, `lttng_event_field`, `lttng_type`, enum descriptors/entries, and dynamic context values.
- ABI command argument union: `ust_args`, including channel, stream, field list, and app context arms.
- Probe metadata begins in the visible tail: `lttng_probe_desc`, `lttng_event_desc`, tracepoint/field list iterator structs.
- Many structs include explicit padding fields, suggesting ABI stability concerns are central.

Integration role:
- This file acts as a baseline ABI description for LTTng-UST 2.12 on x86_64 Linux. It can be consumed by ABI comparison tooling to detect exported symbol changes, type layout changes, function signature changes, and dependency changes.
- The visible corpus ties together userspace tracing runtime pieces: tracepoint/probe metadata, session/channel/event registration, ring-buffer transport, Unix socket communication with sessiond, FD tracking, fork/namespace credential hooks, and signal-safe diagnostic formatting.

Risks and review notes:
- The exported ABI surface is broad and includes many internal-looking names with default visibility. Accidental removal, signature changes, or layout changes could be ABI-breaking even for symbols that look private.
- The ABI depends on exact sizes/layouts of structs with many padding fields; changes to padding, bitfield placement, enum values, or pointer-sized fields matter.
- Several declarations reference libc/glibc implementation types such as `_IO_FILE`, `fpos_t`, `sigset_t`, and `__va_list_tag`; ABI comparisons may be sensitive to toolchain/libc capture environment.
- The communication structs contain fixed-size arrays and variable-length payload conventions (`data[]`, length fields, FD passing), so size and offset changes are especially compatibility-sensitive.
- The chunk is partial: `lttng-probes.c` is cut off mid-declaration, and later ABI instructions/symbol details may appear in subsequent chunks.

### Chunk 2: `chunk-3152f62856b2-00002-of-00003`

## `sources/lttng-ust/extras/abi/2.12/x86_64-pc-linux-gnu/liblttng-ust.so.0.xml`

Partial ABI XML dump for `liblttng-ust.so.0` on 64-bit Linux. This chunk records exported ELF symbols, C type layouts, enum values, function signatures, source file paths, and header-origin line numbers for many `liblttng-ust` compilation units. It is ABI/binary-tooling material rather than handwritten runtime logic.

Purpose and integration role:
- Serves as an ABI description/baseline for LTTng-UST 2.12, likely consumed by ABI comparison tooling.
- Captures public/default-visibility symbols from multiple source files: probes, contexts, events, filters, ELF helpers, statedump, trace formatting/logging, string utilities, perf counters, core transport, dynamic types, and ring buffer client code.
- The XML preserves architecture-sensitive details: 64-bit pointer sizes, struct sizes, member offsets, bitfield offsets, flexible arrays, callback signatures, and enum numeric values.

Important visible symbols and areas:
- Probe registration/listing from `lttng-probes.c`: `lttng_probe_register`, `lttng_probe_unregister`, `ltt_probe_register`, `ltt_probe_unregister`, event/field list getters and prune helpers.
- Context provider API from `lttng-context-provider.c`: `lttng_ust_context_provider_register`, `lttng_ust_context_provider_unregister`, `lttng_ust_add_app_context_to_ctx_rcu`; struct `lttng_ust_context_provider` contains `name`, `get_size`, `record`, `get_value`, and `cds_hlist_node`.
- Built-in context add/reset/fixup APIs: `vtid`, `vpid`, `pthread_id`, `procname`, `ip`, `cpu_id`, namespace contexts, uid/gid variants, and perf counters.
- Context management from `lttng-context.c`: `lttng_static_ctx`, `lttng_context_init/exit`, `lttng_session_context_init`, `lttng_context_add_rcu`, `lttng_append_context`, `lttng_remove_context_field`, `lttng_destroy_context`, provider setters, and name lookup helpers.
- Event/session/enabler control from `lttng-events.c`: session create/destroy/enable/disable/statedump, channel enable/disable, enabler create/enable/disable/attach context/bytecode/exclusion, pending events, statedump handling, and provider unregister.
- Filter subsystem from `lttng-filter*.c`: `filter_op` enum values `0..100`, bytecode runtime structures, validation/specialization/interpreter entry points, bytecode attach/free/link helpers, and `print_op`.
- ELF helper ABI from `lttng-ust-elf.c`: `lttng_ust_elf_create/destroy`, `is_pic`, `get_memsz`, `get_build_id`, `get_debug_link`, plus visible ELF header/section header wrapper layouts.
- Statedump ABI from `lttng-ust-statedump.c`: tracepoint globals for `lttng_ust_lib` and `lttng_ust_statedump`, `dl_state_table[256]`, `do_lttng_ust_statedump`, `lttng_ust_dl_update`, init/destroy.
- Trace helpers: `_lttng_ust_tracef(const char*, ...)` and many `_lttng_ust_tracelog_TRACE_*` variadic functions with `file`, `line`, `func`, `fmt`.
- Core helpers from `ust-core.c`: transport register/unregister/find, enum lookup, dummy context callbacks, and app-context detection.
- Ring-buffer-related layouts appear heavily: `lttng_ust_lib_ring_buffer_ctx`, `lttng_ust_shm_handle`, `shm_object`, `shm_ref`, `lttng_ust_lib_ring_buffer_config`, callback tables, crash ABI, backend structs, and ring buffer client callback extensions.

Dependencies visible in the XML:
- LTTng headers: `../include/lttng/ust-events.h`, `ust-abi.h`, `ust-context-provider.h`, `ringbuffer-config.h`, `ust-elf.h`, tracef/tracelog headers.
- Ring buffer internals: `../libringbuffer/shm_types.h`, `shm_internal.h`, `frontend_types.h`, `backend_types.h`, `vatomic.h`.
- Userspace RCU-style list/hash types: `cds_list_head`, `cds_hlist_node`, `cds_hlist_head`.
- System/kernel ABI types: `stdint` typedefs, `off_t`, `timer_t`, Linux `perf_event_attr`, `__u32`, `__u64`, `__s32`.

Risks and ABI-sensitive notes:
- This is a partial chunk; declarations before and after the chunk are unavailable, so type-id definitions may be referenced without full context.
- Struct layouts are ABI-critical. Offsets such as `31`, `30`, or small bit offsets likely represent bitfields; tooling must not treat them like byte offsets.
- Flexible arrays and open-ended arrays appear as `size-in-bits='infinite'`, e.g. bytecode data, exclusion names, shared-memory object arrays.
- Many internal-looking structs and globals have default visibility in this ABI dump, so accidental layout or symbol changes could become ABI breaks.
- Variadic functions, callback tables, and function-pointer fields are high-risk for signature drift.
- The file is architecture-specific: pointer width, `long`, `off_t`, bitfield packing, and struct padding are tied to `x86_64-pc-linux-gnu`.

Study notes:
- Read this as a binary contract map, not as implementation source.
- Track exported `function-decl` and `var-decl` entries first; then follow their `type-id` references into struct/function-pointer layouts.
- For ABI comparisons, prioritize changes to exported symbol names, parameter/return types, enum values, struct sizes, member offsets, and callback table layouts.
- The filter VM area is especially useful for compiler/runtime study: bytecode op enum, validator, specializer, interpreter, and runtime linking are all visible in this chunk.

### Chunk 3: `chunk-3152f62856b2-00003-of-00003`

## `sources/lttng-ust/extras/abi/2.12/x86_64-pc-linux-gnu/liblttng-ust.so.0.xml`

This chunk is the tail of an ABI dump for `liblttng-ust.so.0` on `x86_64-pc-linux-gnu`. Its purpose is to describe exported binary surface, type layouts, and symbol signatures, not implementation logic. The visible portion concentrates on ring-buffer internals, shared-memory plumbing, clock/getcpu override hooks, and a few process-global variables that consumers or ABI-check tooling may rely on.

Important visible type/layout declarations:
- `channel_backend` from `backend_types.h` exposes layout-sensitive fields such as `buf_size_order`, `extra_reader_sb`, `num_subbuf`, `start_tsc`, `priv_data`, embedded `config`, `name[255]`, `padding[64]`, and flexible array `buf[]`. The exact bit offsets matter because this file is ABI-oriented.
- Several anonymous unions encode the shared-memory handle pattern: a `shm_ref` overlaid with typed pointers like `void **`, `lttng_ust_lib_ring_buffer *`, `commit_counters_cold *`, and `uint64_t *`. This is a strong signal that many runtime objects are referenced indirectly through shared-memory object tables rather than raw process-local pointers.
- `commit_counters_cold` is a compact structure with `v_atomic cc_sb` plus padding, suggesting careful cacheline/layout control.
- `lttng_trace_clock` is a callback table of function pointers: `read64`, `freq`, `uuid`, `name`, `description`. The global `lttng_trace_clock` pointer and setter functions form the trace-clock override API.
- `lttng_ust_lib_ring_buffer_ctx` from `ringbuffer-config.h` is the frontend reservation/write context. Visible fields include channel/buffer pointers, `handle`, sizing/alignment fields, CPU, offsets, `tsc`, flags, context length, instruction pointer, and backend page pointer. This is a key cross-layer data structure.

Important exported symbols/configuration surface:
- Ring buffer client callback globals: `lttng_client_callbacks_discard`, `_discard_rt`, `_overwrite`, `_overwrite_rt`, and `lttng_client_callbacks_metadata`, with matching `*_init` / `*_exit` functions. These appear to register policy variants for discard/overwrite and RT/non-RT modes.
- Clock override API: `lttng_ust_trace_clock_set_read64_cb`, `_set_freq_cb`, `_set_uuid_cb`, `_set_name_cb`, `_set_description_cb`, plus `lttng_ust_enable_trace_clock_override` and `lttng_ust_clock_init`.
- CPU override API: global function pointer `lttng_get_cpu`, with `lttng_ust_getcpu_override` and `lttng_ust_getcpu_init`.
- Frontend globals: `lttng_crash_magic_xor`, `lib_ring_buffer_nesting`, and `lttng_ust_ringbuffer_set_allow_blocking`.
- SMP global: `__num_possible_cpus` and initializer `_get_num_possible_cpus`.

Integration role:
- `ring_buffer_backend.c` exports low-level buffer creation/reset/free and read/address helpers such as `lib_ring_buffer_read`, `lib_ring_buffer_read_cstr`, `lib_ring_buffer_read_offset_address`, and `lib_ring_buffer_offset_address`. This is the memory-layout and raw access layer.
- `ring_buffer_frontend.c` exports higher-level lifecycle and consumer/producer operations: `channel_create`, `channel_destroy`, `channel_get_ring_buffer`, stream-fd close helpers, read open/release, snapshots, consumer movement, subbuffer get/put, slow-path reserve/switch/deliver, and TLS/signal setup. This is the operational API above the backend.
- `shm.c` provides the shared-memory object table and allocation primitives: `shm_object_table_create`, `shm_object_table_alloc`, append-from-shm/memory variants, `zalloc_shm`, `align_shm`, and destruction. The ring buffer ABI clearly depends on these shared-memory abstractions.
- The visible dependencies are header-driven: `backend_types.h`, `frontend_types.h`, `ringbuffer-config.h`, `clock.h`, `getcpu.h`, and the implicit `lttng_ust_shm_handle` / `shm_object` ecosystem.

Risks and compatibility notes:
- This file is architecture- and version-specific (`2.12`, `x86_64`); structure sizes, padding, and bit offsets are ABI commitments for this target only.
- The anonymous `shm_ref`/pointer unions are high-risk ABI points: any layout drift breaks shared-memory object interpretation.
- Callback-based override APIs (`lttng_trace_clock`, `lttng_get_cpu`) are easy to misuse if initialization order or override enablement is wrong; the ABI shows setters/init hooks but not safety checks.
- The frontend exports many slow-path and lifecycle functions with shared-memory handles and raw offsets/counts; this suggests concurrency and ordering correctness are central, but not inspectable from this chunk alone.
- Because this is an ABI dump, symbol presence is visible, but semantics, invariants, and error handling are mostly not.

Study notes:
- Treat this XML as ground truth for exported symbol names, signatures, and type layout when studying binary compatibility.
- Follow the filepaths/line numbers in comments to locate the corresponding C headers and source if deeper behavior is needed.
- The clearest subsystem split in this chunk is: client policy callbacks, clock/getcpu overrides, backend memory access, frontend channel/buffer lifecycle, shared-memory allocator/table, and CPU-topology support.
- For future review, compare these entries against newer ABI XML versions to spot compatibility changes in struct layout or exported symbol set.
