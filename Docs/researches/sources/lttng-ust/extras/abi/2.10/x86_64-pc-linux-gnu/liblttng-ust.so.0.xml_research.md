# Research: sources/lttng-ust/extras/abi/2.10/x86_64-pc-linux-gnu/liblttng-ust.so.0.xml

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/lttng-ust/extras/abi/2.10/x86_64-pc-linux-gnu/liblttng-ust.so.0.xml`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/lttng-ust/extras/abi/2.10/x86_64-pc-linux-gnu/liblttng-ust.so.0.xml/chunk-725e5b6c936d-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/lttng-ust/extras/abi/2.10/x86_64-pc-linux-gnu/liblttng-ust.so.0.xml/chunk-725e5b6c936d-00002-of-00003_research.md` |
| 3 | 524288-567593 | `Docs/researches/chunks/sources/lttng-ust/extras/abi/2.10/x86_64-pc-linux-gnu/liblttng-ust.so.0.xml/chunk-725e5b6c936d-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-725e5b6c936d-00001-of-00003`

## `sources/lttng-ust/extras/abi/2.10/x86_64-pc-linux-gnu/liblttng-ust.so.0.xml`

**Purpose:** Partial ABI corpus XML for `liblttng-ust.so.0` on `elf-amd-x86_64`. It records ELF dependencies, exported function and variable symbols, C type layouts, and function signatures used for ABI comparison/regression checks.

**Dependencies:** The ELF `NEEDED` list includes `liblttng-ust-tracepoint.so.0`, `librt`, `libdl`, `liburcu-bp`, `liburcu-cds`, `libpthread`, `libc`, and the x86-64 dynamic loader. This ties the ABI snapshot to LTTng UST, Userspace RCU, glibc, pthreads, dynamic loading, and realtime APIs.

**Important exported symbols visible:**
- Safe/signal-oriented formatting and I/O helpers: `ust_safe_snprintf`, `ust_safe_vsnprintf`, `ust_safe_vfprintf`, `ust_safe_fflush`, `ust_safe_mbrtowc`, `patient_write`, `patient_send`.
- UST communication helpers: `ustcomm_connect_unix_sock`, `ustcomm_create_unix_sock`, `ustcomm_send_unix_sock`, `ustcomm_recv_unix_sock`, FD passing helpers, app command/reply helpers, channel/stream receive helpers, registration helpers.
- Lifecycle and synchronization: `lttng_ust_init`, `lttng_ust_exit`, `ust_lock`, `ust_unlock`, fork hooks `ust_before_fork`, `ust_after_fork_parent`, `ust_after_fork_child`.
- ABI/object handle management: `lttng_abi_create_root_handle`, `lttng_abi_map_channel`, `objd_ops`, `lttng_ust_objd_unref`, `lttng_ust_obj_get_name`, `lttng_ust_objd_table_owner_cleanup`.
- Probe/listing API: `lttng_probe_register`, `lttng_probe_unregister`, legacy aliases `ltt_probe_register`, `ltt_probe_unregister`, event/field list pruning and iteration helpers.
- Many internal-looking ring buffer, context, filter, session, transport, ELF, statedump, and tracepoint symbols are globally visible.

**Important variable symbols visible:**
- Tracepoint objects/providers such as `__tracepoint_lttng_ust_tracef___event`, `__tracepoint_lttng_ust_tracelog___TRACE_*`, `__tracepoint_provider_lttng_ust_*`.
- Runtime globals: `global_apps`, `local_apps`, `lttng_ust_loaded`, `ust_loglevel`, `lttng_get_cpu`, `lttng_trace_clock`, `lttng_static_ctx`.
- TLS symbol: `lib_ring_buffer_nesting`.
- Weak symbols include `lttng_ust_malloc_wrapper_init`, `lttng_ust_loaded`, and `__tracepoints__disable_destructors`.

**ABI/type configuration visible:**
- Snapshot is 64-bit C99 with GCC/glibc-derived type layouts.
- `LTTNG_UST_LFILE` wraps `struct __lttng_ust_sFILE`, a custom stdio-like structure used by bundled `snprintf` implementation files.
- Communication ABI includes `ustcomm_ust_msg` and `ustcomm_ust_reply`, both with large tagged unions carrying channel, stream, event, context, version, tracepoint, filter, and exclusion payloads.
- Public protocol structs include `lttng_ust_channel`, `lttng_ust_stream`, `lttng_ust_event`, `lttng_ust_context`, `lttng_ust_perf_counter_ctx`, `lttng_ust_tracepoint_iter`, and `lttng_ust_field_iter`.
- Event metadata types include `lttng_type`, `lttng_basic_type`, `lttng_integer_type`, `lttng_float_type`, `lttng_enum_desc`, `lttng_enum_entry`, and dynamic value/context types.
- Session/channel structures expose large hash tables using `cds_hlist_head[4096]`, making layout sensitive to Userspace RCU headers.

**Integration role:** This file is an ABI baseline for the x86_64 build of LTTng UST 2.10. It can be consumed by ABI checking tools to detect symbol, signature, enum, struct layout, variable size, TLS, and dependency drift between builds.

**Risks:**
- The ABI surface is broad and includes many internal-looking global symbols, so accidental changes to implementation details may become ABI breaks.
- Generated layout includes glibc/GCC header details such as `_IO_FILE`, `fpos_t`, `__va_list_tag`, `pthread_t`, and `sigset_t`; ABI comparisons may vary with compiler/libc versions.
- Several struct members appear as bitfield-like offsets such as `layout-offset-in-bits='31'` or `30`; reviewers should treat those as generated ABI data, not normal byte-aligned fields.
- Fixed padding arrays are common and ABI-relevant. Changing padding, enum values, union members, or array lengths can break protocol compatibility.
- This is only chunk 1 of 3 and ends inside `lttng-context-provider.c`, so later functions/types in that translation unit and subsequent ABI instructions are not visible here.

**Study notes:**
- Start from the top-level ELF symbol lists to understand exported ABI before drilling into individual `abi-instr` units.
- Treat `ust-comm.h` and `ust-abi.h` structs as protocol-critical because they describe messages exchanged with sessiond and object-handle commands.
- Pay special attention to exported weak symbols and TLS symbols; they often affect loader behavior and runtime interposition.
- For compatibility work, compare both symbol presence and concrete struct sizes/field offsets, not just function names.

### Chunk 2: `chunk-725e5b6c936d-00002-of-00003`

## `sources/lttng-ust/extras/abi/2.10/x86_64-pc-linux-gnu/liblttng-ust.so.0.xml`

**Purpose**  
This chunk is a generated ABI description for `liblttng-ust.so.0` on `x86_64-pc-linux-gnu`, not hand-written implementation code. It records exported symbols, type layouts, enum values, pointer/function signatures, source file origins, and ELF symbol identities. In this slice, the ABI surface covers context handling, sessions/channels/enablers, filter bytecode, ELF/statedump support, trace helpers, ring-buffer clients/backend, clock/getcpu overrides, and utility helpers.

**Important symbols and configuration visible here**  
The context subsystem is heavily represented: `lttng_context_*`, `lttng_add_*_to_ctx` for built-in fields (`vtid`, `vpid`, `pthread_id`, `procname`, `ip`, `cpu_id`, perf counters), plus provider registration APIs such as `lttng_ust_context_provider_register`, `lttng_ust_context_provider_unregister`, and `lttng_ust_context_set_provider_rcu`. The core data carriers are `lttng_ctx`, `lttng_ctx_field`, `lttng_channel`, `lttng_session`, and `lttng_ust_lib_ring_buffer_ctx`; the latter’s exact field order and offsets are ABI-relevant because callbacks record into it directly.

The session/event control plane is exposed through `lttng_session_create/destroy/enable/disable/statedump`, `lttng_channel_enable/disable`, `lttng_enabler_create/enable/disable`, and attach helpers for bytecode, exclusions, and contexts. Filter support is explicit: `lttng_filter_validate_bytecode`, `lttng_filter_specialize_bytecode`, `lttng_filter_interpret_bytecode`, `lttng_filter_false`, `lttng_enabler_event_link_bytecode`, and cleanup helpers. The `filter_op` enum is a key configuration artifact because it fixes the bytecode instruction set, including arithmetic, comparisons, string ops, casts, context access, and star-glob operations.

Ring-buffer configuration is visible through `lttng_ust_lib_ring_buffer_config` and its enums: allocation mode, sync mode, overwrite/discard mode, output type, backend type, oops consistency, IPI behavior, and wakeup strategy. Callback vtables such as `lttng_ust_lib_ring_buffer_client_cb` and `lttng_ust_client_lib_ring_buffer_client_cb`, plus exported client tables like `lttng_client_callbacks_discard`, `...overwrite`, and `...metadata`, show that the transport/backend layer is selected through structured callback sets rather than a single monolithic implementation.

**Dependencies and integration role**  
This XML ties exported ABI back to headers like `include/lttng/ust-events.h`, `include/lttng/ust-abi.h`, `include/lttng/ringbuffer-config.h`, `include/lttng/ust-elf.h`, and `libringbuffer/*`. The integration story visible in this chunk is:

- Context fields are appended to `lttng_ctx`, attached to sessions/channels/enablers, and recorded through `lttng_ust_lib_ring_buffer_ctx`.
- Enablers attach filter bytecode, exclusions, and contexts, then participate in event activation.
- Filter bytecode flows through validate -> specialize -> interpret/link runtime stages.
- ELF parsing (`lttng_ust_elf_*`) and statedump (`lttng_ust_statedump_*`, `lttng_ust_dl_update`) support binary/module metadata emission.
- Ring-buffer backends expose initialization, memory layout, and read/address helpers (`channel_backend_init/free/reset`, `lib_ring_buffer_read*`, `lib_ring_buffer_*_address`).
- Utility-facing APIs include `tracef`, `tracelog`, star-glob helpers, environment access, dynamic-type lookup, trace-clock override, and CPU-ID override.

**Risks and study notes**  
The main risk surface here is ABI stability: struct sizes, field ordering, enum values, and callback signatures are all frozen by consumers of the shared library. `lttng_session`, `lttng_channel`, ring-buffer structs, shared-memory structs, and crash ABI structs are especially sensitive because their layouts are exported. This file is also architecture-specific, so widths/offsets here should not be generalized beyond `x86_64`. Because this is generated ABI metadata, it does not describe behavior, locking, ownership, or error semantics; it only proves the binary contract.

For study, use the `filepath` and `line` attributes as a map back to real implementation files. Repeated type declarations across `<abi-instr>` blocks are useful: they show which subsystems depend on the same layout. The most productive paths in this chunk are the context pipeline, the filter bytecode pipeline, and the ring-buffer callback/configuration interfaces, since they connect many exported symbols and most of the ABI-heavy structs.

### Chunk 3: `chunk-725e5b6c936d-00003-of-00003`

## `sources/lttng-ust/extras/abi/2.10/x86_64-pc-linux-gnu/liblttng-ust.so.0.xml`

**Purpose:**  
This chunk is the tail of an ABI corpus XML for `liblttng-ust.so.0` on `x86_64-pc-linux-gnu`. It records exported ABI-visible C declarations from LTTng-UST ring buffer implementation files, including structure layout, enum values, global variables, and function signatures. The file is likely used for ABI comparison/regression tooling rather than runtime execution.

**Important Symbols / Configuration:**  
Visible ABI instructions cover `libringbuffer` sources:

- `ring_buffer_backend.c`
  - `lib_ring_buffer_backend_reset`
  - `lib_ring_buffer_backend_create`

- `ring_buffer_frontend.c`
  - `struct lttng_ust_lib_ring_buffer_ctx`, size `960` bits / `120` bytes.
  - Public fields include `chan`, `priv`, `handle`, `data_size`, `largest_align`, `cpu`, `buf`, `slot_size`, offsets, `tsc`, flags, context length, `ip`, `priv2`, padding, and `backend_pages`.
  - `enum switch_mode`:
    - `SWITCH_ACTIVE = 0`
    - `SWITCH_FLUSH = 1`
  - Globals:
    - `uint8_t lttng_crash_magic_xor[16]`
    - `unsigned int lib_ring_buffer_nesting`
  - Ring-buffer lifecycle/control functions:
    - `channel_create`, `channel_destroy`, `channel_reset`
    - `lib_ring_buffer_create`, `lib_ring_buffer_reset`
    - `lib_ring_buffer_open_read`, `lib_ring_buffer_release_read`
    - `lib_ring_buffer_get_subbuf`, `lib_ring_buffer_put_subbuf`
    - `lib_ring_buffer_snapshot`, `lib_ring_buffer_snapshot_sample_positions`
    - `lib_ring_buffer_move_consumer`
    - `lib_ring_buffer_reserve_slow`
    - `lib_ring_buffer_switch_slow`
    - `lib_ring_buffer_check_deliver_slow`
  - Channel/stream fd helpers:
    - `channel_handle_create`
    - `channel_handle_add_stream`
    - `channel_handle_get_nr_streams`
    - `channel_get_ring_buffer`
    - `ring_buffer_channel_close_wait_fd`
    - `ring_buffer_channel_close_wakeup_fd`
    - `ring_buffer_stream_close_wait_fd`
    - `ring_buffer_stream_close_wakeup_fd`
  - Initialization/fixup:
    - `lttng_ust_ringbuffer_set_allow_blocking`
    - `lttng_fixup_ringbuffer_tls`
    - `lib_ringbuffer_signal_init`

- `shm.c`
  - Shared-memory object/table management:
    - `shm_object_table_create`
    - `shm_object_table_alloc`
    - `shm_object_table_append_shm`
    - `shm_object_table_append_mem`
    - `shm_object_table_destroy`
    - `zalloc_shm`
    - `align_shm`

- `smp.c`
  - Global:
    - `int __num_possible_cpus`
  - Function:
    - `_get_num_possible_cpus`

**Dependencies / ABI Types:**  
The declarations depend heavily on previously defined ABI type IDs not fully visible in this chunk, including `lttng_ust_lib_ring_buffer`, `channel`, `channel_backend`, `lttng_ust_shm_handle`, `shm_object`, `shm_object_table`, `shm_ref`, `lttng_ust_lib_ring_buffer_config`, `size_t`, `uint32_t`, `uint64_t`, and `int64_t`.

**Integration Role:**  
This section describes the public/global ABI surface for LTTng-UST’s shared-memory-backed ring buffer subsystem. The frontend APIs coordinate channel creation, stream registration, buffer reads/snapshots, sub-buffer switching, delivery checks, and consumer movement. The backend and `shm.c` APIs provide lower-level buffer/shared-memory setup. The `smp.c` symbols expose CPU-count initialization used by per-CPU stream/channel logic.

**Risks:**  
- ABI compatibility is sensitive to the exact size and layout of `lttng_ust_lib_ring_buffer_ctx`; offsets and field ordering are explicitly captured.
- Several internal-looking functions are exported with default visibility, so changing signatures, visibility, enum values, or global variable types could be ABI-breaking.
- File descriptor and shared-memory APIs expose ownership/lifecycle risks: mismatched create/destroy or close operations could cause leaks or invalid mappings.
- Slow-path ring-buffer functions accept raw pointers and offsets, so ABI consumers must match the exact expected data model.

**Study Notes:**  
Use this chunk as an ABI map, not as behavioral source. The most important study target is the interaction between `channel_create`, `channel_handle_create/add_stream`, `lib_ring_buffer_create`, and the shared-memory object table functions. For ABI review, prioritize changes to exported symbols, `switch_mode` enum values, and `lttng_ust_lib_ring_buffer_ctx` layout.
