# Research: sources/lttng-ust/extras/abi/2.11/x86_64-pc-linux-gnu/liblttng-ust.so.0.xml

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/lttng-ust/extras/abi/2.11/x86_64-pc-linux-gnu/liblttng-ust.so.0.xml`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/lttng-ust/extras/abi/2.11/x86_64-pc-linux-gnu/liblttng-ust.so.0.xml/chunk-e1f4456df798-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/lttng-ust/extras/abi/2.11/x86_64-pc-linux-gnu/liblttng-ust.so.0.xml/chunk-e1f4456df798-00002-of-00003_research.md` |
| 3 | 524288-572417 | `Docs/researches/chunks/sources/lttng-ust/extras/abi/2.11/x86_64-pc-linux-gnu/liblttng-ust.so.0.xml/chunk-e1f4456df798-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-e1f4456df798-00001-of-00003`

## `sources/lttng-ust/extras/abi/2.11/x86_64-pc-linux-gnu/liblttng-ust.so.0.xml`

This chunk is an ABI corpus for `liblttng-ust.so.0` on `elf-amd-x86_64`, not handwritten implementation. It records exported ELF symbols, dependency libraries, C type layouts, and function signatures used for ABI comparison.

Purpose: preserve the public and accidentally-public ABI surface of LTTng UST 2.11 for x86_64. The file is relevant to binary compatibility checks because it captures symbol names, binding, visibility, object sizes, TLS objects, struct layouts, enum values, pointer sizes, and function prototypes.

Dependencies visible: `liblttng-ust-tracepoint.so.0`, `librt.so.1`, `libdl.so.2`, `libnuma.so.1`, `liburcu-bp.so.6`, `liburcu-cds.so.6`, `libpthread.so.0`, `libc.so.6`, and the x86_64 dynamic loader. This confirms the library integrates with userspace RCU, pthreads, dynamic loading, NUMA, realtime APIs, and tracepoint support.

Important exported symbol groups include safe formatting helpers (`ust_safe_snprintf`, `ust_safe_vsnprintf`, `ust_safe_vfprintf`, `ust_safe_fflush`, `ust_safe_mbrtowc`, `__sflush`, `__sfvwrite`, `__swsetup`), communication helpers (`ustcomm_*` Unix socket send/recv, FD passing, registration, app command/reply functions), fd tracking (`lttng_ust_init_fd_tracker`, lock/unlock, add/delete fd, safe close/fclose/closefrom), core lifecycle and fork handling (`lttng_ust_init`, `lttng_ust_exit`, `ust_before_fork`, `ust_after_fork_parent`, `ust_after_fork_child`), object-descriptor ABI (`lttng_abi_create_root_handle`, `objd_ops`, `lttng_ust_objd_unref`, owner cleanup), probe registration/listing (`lttng_probe_register`, `ltt_probe_register`, unregister variants, event/field list iterators), and many ring-buffer/session/context functions listed in the ELF symbol table.

Important data/configuration captured: `ust_loglevel` is a global volatile enum with values `UST_LOGLEVEL_UNKNOWN`, `NORMAL`, and `DEBUG`; `lttng_ust_loaded` is weak; `lttng_ust_malloc_wrapper_init` is weak. Tracepoint provider and tracepoint objects are exported as data symbols, including `__tracepoint_lttng_ust_tracef___event`, tracelog levels, statedump events, and lib load/unload/build-id/debug-link events. TLS exposure is visible through `lib_ring_buffer_nesting`.

ABI-sensitive layouts visible include `LTTNG_UST_LFILE` and `__lttng_ust_sbuf` for the private snprintf/stdio clone, `ustcomm_ust_msg` and `ustcomm_ust_reply` for session daemon protocol messages, `lttng_session`, `lttng_channel`, `lttng_ctx`, `lttng_ctx_field`, `lttng_event_field`, `lttng_type`, enum descriptors/entries, tracepoint descriptors, probe descriptors, and fd/socket state such as `sock_info`. Several structs deliberately include padding and deprecated fields, which are important ABI-stability markers.

Integration role: this file sits under `extras/abi/2.11/...`, so it likely acts as a reference ABI snapshot for tests or release validation. It connects source-level declarations from `snprintf`, `liblttng-ust-comm`, and `liblttng-ust` compile units into one binary-level contract for `liblttng-ust.so.0`.

Risks: many global symbols appear exported with default visibility, including internal-looking helpers and data structures. Any rename, visibility change, struct field movement, enum renumbering, padding change, or signature change could become an ABI break. Wire-format structs such as `ustcomm_ust_msg`, `ustcomm_ust_reply`, `lttng_ust_event`, and `lttng_ust_context` are especially sensitive because they cross process boundaries. The chunk also shows some odd bit offsets such as `31`/`30` for bitfields or packed fields; ABI tools should be trusted over casual visual inspection here.

Study notes: read this as generated ABI evidence, not implementation logic. For compatibility work, compare symbol presence/binding/visibility first, then inspect struct sizes and member offsets for protocol and public header types. For debugging LTTng UST behavior, use the function groups here as a map: communication with `sessiond`, object descriptor dispatch, probe discovery, fd tracking, safe logging/formatting, and process lifecycle/fork recovery are all major integration surfaces visible in this chunk.

### Chunk 2: `chunk-e1f4456df798-00002-of-00003`

## `sources/lttng-ust/extras/abi/2.11/x86_64-pc-linux-gnu/liblttng-ust.so.0.xml`

**Purpose:** Partial ABI XML dump for `liblttng-ust.so.0` on `x86_64-pc-linux-gnu`, covering exported/default-visible data types, variables, and functions from many `liblttng-ust` and `libringbuffer` compilation units. This chunk is ABI/binary-tooling source rather than handwritten implementation.

**Important symbols/configuration:**
- Context APIs: `lttng_context_*`, `lttng_add_*_to_ctx`, `lttng_ust_context_provider_{register,unregister}`, `lttng_ust_context_set_provider_rcu`, and global `lttng_static_ctx`.
- Event/session APIs: `lttng_session_{create,destroy,enable,disable,statedump,active}`, `lttng_channel_{enable,disable}`, `lttng_enabler_*`, `_lttng_get_sessions`, `synchronize_trace`.
- Filter ABI: `filter_op` enum has opcode values `0..100`, with bytecode validation/specialization/interpreter entry points: `lttng_filter_validate_bytecode`, `lttng_filter_specialize_bytecode`, `lttng_filter_interpret_bytecode`, `lttng_filter_false`.
- ELF/statedump support: `lttng_ust_elf_*` APIs expose build-id, debug-link, PIC, memory-size, create/destroy helpers; statedump exports tracepoint variables and `do_lttng_ust_statedump`, `lttng_ust_dl_update`, init/destroy functions.
- Trace helpers: `_lttng_ust_tracef` and many `_lttng_ust_tracelog_TRACE_*` variadic functions, plus tracepoint provider globals.
- Ring buffer/client ABI: visible structs include `lttng_ust_lib_ring_buffer_ctx`, `lttng_ust_lib_ring_buffer_config`, `lttng_ust_lib_ring_buffer_client_cb`, client callback globals for discard/overwrite/metadata variants, and init/exit functions for each client.
- Clock/getcpu/environment hooks: `lttng_ust_trace_clock_set_*_cb`, `lttng_ust_enable_trace_clock_override`, `lttng_ust_clock_init`, `lttng_ust_getcpu_override`, `lttng_ust_getcpu_init`, `lttng_getenv`, `lttng_ust_getenv_init`.
- Shared-memory/ring-buffer layout types are explicitly captured: `shm_object`, `shm_object_table`, `lttng_ust_shm_handle`, `shm_ref`, `channel_backend`, `lttng_crash_abi`, commit counters, backend subbuffer/count/page references.
- ABI-sensitive sizes and offsets are embedded, e.g. `lttng_ust_lib_ring_buffer_ctx` is `960` bits, `lttng_channel` is `960` bits, `lttng_session` is `525504` bits, and `lttng_crash_abi` is `992` bits.

**Dependencies visible in the chunk:**
- Header-originated ABI from `../include/lttng/ust-events.h`, `../include/lttng/ust-abi.h`, `../include/lttng/ringbuffer-config.h`, `../include/lttng/ust-elf.h`, tracef/tracelog headers, and `libringbuffer` headers.
- System type dependencies from glibc/Linux headers: `stdint-*`, `sys/types.h`, `asm-generic/int-ll64.h`, `timer_t`.
- Internal data structures depend heavily on Userspace RCU list/hash types such as `cds_list_head`, `cds_hlist_node`, and `cds_hlist_head`.

**Integration role:**
- This file is likely consumed by ABI comparison tooling to ensure the exported ABI of `liblttng-ust.so.0` remains stable across builds/releases.
- The chunk maps source-level C declarations to ELF symbol IDs, making it useful for detecting incompatible changes in function signatures, struct layouts, enum values, exported globals, and callback-table contracts.
- Ring-buffer, context, filter, event/session, statedump, and clock subsystems all meet here as a single binary interface surface.

**Risks:**
- Struct layout changes are high risk: many structs include explicit offsets, flexible arrays, padding, bitfields, anonymous unions, and shared-memory references.
- Enum value drift is ABI-breaking for binary protocols, especially `filter_op`, ring-buffer mode/output/backend enums, and enabler types.
- Callback table changes in `lttng_ust_lib_ring_buffer_client_cb`, `lttng_ust_client_lib_ring_buffer_client_cb`, or `lttng_trace_clock` can break out-of-tree users compiled against previous layouts.
- Variadic trace/log functions expose stable call signatures but are hard to validate mechanically beyond ABI shape.
- Some layout offsets shown as small values such as `31`, `30`, etc. appear to represent bitfield positions; ABI tooling consumers must interpret these correctly.

**Study notes:**
- Read this as an ABI contract, not implementation logic.
- Track symbol names, return types, parameter types, struct sizes, member offsets, enum numeric values, and exported globals.
- Pay special attention to duplicated type declarations across compilation units; identical C types may receive different `type-id-*` values in the XML.
- For ring-buffer and shared-memory work, focus on `lttng_crash_abi`, `shm_ref`, `lttng_ust_shm_handle`, `channel_backend`, and client callback structs because they encode cross-process/shared-memory assumptions.

### Chunk 3: `chunk-e1f4456df798-00003-of-00003`

## `sources/lttng-ust/extras/abi/2.11/x86_64-pc-linux-gnu/liblttng-ust.so.0.xml`

**Purpose:** Partial tail of an ABI corpus XML for `liblttng-ust.so.0` on `x86_64-pc-linux-gnu`. This chunk records exported ELF-visible declarations from LTTng UST ring buffer implementation files, especially `libringbuffer/ring_buffer_backend.c`, `ring_buffer_frontend.c`, `shm.c`, and `smp.c`.

**Important symbols/configuration:**

- Backend ring buffer API:
  - `channel_backend_init/free/reset`
  - `lib_ring_buffer_backend_create/reset/read`
  - Uses `channel_backend*`, `lttng_ust_lib_ring_buffer_backend*`, `lttng_ust_shm_handle*`, `shm_object*`.
- Frontend ring buffer API:
  - Lifecycle: `channel_create`, `channel_destroy`, `channel_reset`, `lib_ring_buffer_create`, `lib_ring_buffer_reset`.
  - Reader/consumer flow: `lib_ring_buffer_open_read`, `release_read`, `snapshot`, `snapshot_sample_positions`, `move_consumer`, `get_subbuf`, `put_subbuf`.
  - Slow paths: `lib_ring_buffer_reserve_slow`, `lib_ring_buffer_switch_slow`, `lib_ring_buffer_check_deliver_slow`.
  - FD helpers: `ring_buffer_channel_close_wait_fd`, `ring_buffer_channel_close_wakeup_fd`, `ring_buffer_stream_close_wait_fd`, `ring_buffer_stream_close_wakeup_fd`.
  - TLS/signal setup: `lttng_fixup_ringbuffer_tls`, `lib_ringbuffer_signal_init`.
- Shared-memory API:
  - `shm_object_table_create`, `shm_object_table_alloc`, `append_shm`, `append_mem`, `destroy`.
  - Allocation helpers: `zalloc_shm`, `align_shm`.
- SMP API:
  - Global `__num_possible_cpus`.
  - `_get_num_possible_cpus`.
- Visible data declarations:
  - `lttng_crash_magic_xor`
  - `lib_ring_buffer_nesting`
- Struct layout captured:
  - `struct lttng_ust_lib_ring_buffer_ctx`, size `960` bits.
  - Important fields include `chan`, `priv`, `handle`, `data_size`, `largest_align`, `cpu`, `buf`, `slot_size`, offsets, `tsc`, `rflags`, `ctx_len`, `ip`, `priv2`, `padding2[4]`, and `backend_pages`.
- Enum:
  - `enum switch_mode` with `SWITCH_ACTIVE = 0`, `SWITCH_FLUSH = 1`.

**Dependencies:** This chunk depends heavily on type declarations defined elsewhere in the ABI corpus via `type-id-*` references. Visible external concepts include LTTng UST channels, ring buffers, shared-memory handles, shared-memory objects, stream file descriptors, CPU IDs, timestamp counters, and wait/wakeup FDs.

**Integration role:** The XML acts as ABI metadata for binary compatibility tooling. It maps exported symbols to C source locations, parameter/return types, struct layouts, enum values, ELF symbol IDs, visibility, binding, and target address size. This is useful for comparing ABI changes across LTTng UST versions.

**Risks:** Struct layout and exported function signatures are ABI-sensitive. Changes to `lttng_ust_lib_ring_buffer_ctx` field order, size, padding, pointer widths, enum values, or exported symbol signatures could break consumers or ABI comparison baselines. Many functions expose low-level synchronization, shared-memory, FD, and CPU-specific behavior, so incorrect ABI drift may show up as runtime tracing, mmap, or consumer/producer failures.

**Study notes:** Treat this as generated ABI evidence, not implementation logic. The chunk shows what is exported and layout-relevant, but not function bodies. Earlier type definitions are unavailable here, so referenced `type-id-*` meanings should only be resolved from other ABI corpus chunks, not inferred beyond comments shown in this fragment.
