# Research: sources/lttng-ust/extras/abi/2.11/x86_64-pc-linux-gnu/liblttng-ust-ctl.so.4.xml

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/lttng-ust/extras/abi/2.11/x86_64-pc-linux-gnu/liblttng-ust-ctl.so.4.xml`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/lttng-ust/extras/abi/2.11/x86_64-pc-linux-gnu/liblttng-ust-ctl.so.4.xml/chunk-0f23a6af287a-00001-of-00002_research.md` |
| 2 | 262144-456890 | `Docs/researches/chunks/sources/lttng-ust/extras/abi/2.11/x86_64-pc-linux-gnu/liblttng-ust-ctl.so.4.xml/chunk-0f23a6af287a-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-0f23a6af287a-00001-of-00002`

## `sources/lttng-ust/extras/abi/2.11/x86_64-pc-linux-gnu/liblttng-ust-ctl.so.4.xml`

This is an ABI XML corpus for `liblttng-ust-ctl.so.4` on `elf-amd-x86_64`, apparently generated from `liblttng-ust-ctl/ustctl.c` plus included LTTng/URCU/glibc headers. It records dynamic dependencies, exported ELF symbols, type layouts, enum values, struct offsets, and visible function prototypes for ABI comparison.

Dependencies include `librt`, `libdl`, `libnuma`, `liburcu-bp`, `liburcu-cds`, `libpthread`, `libc`, and the x86-64 dynamic loader. The exposed symbol surface is broad: public `ustctl_*` control APIs, `ustcomm_*` Unix socket messaging helpers, ring-buffer/channel/shm helpers, transport registration, clock/getcpu/env/fd-tracker helpers, and some internal-looking symbols such as `channel_backend_init`, `lib_ring_buffer_*`, `shm_object_table_*`, `patient_send`, and safe stdio wrappers.

Important visible global variables include `__num_possible_cpus`, `dt_var_fields`, TLS `lib_ring_buffer_nesting`, several `lttng_client_callbacks_*` pointers, `lttng_crash_magic_xor`, `lttng_get_cpu`, `lttng_trace_clock`, and `ust_loglevel`. These are ABI-significant because they are globally visible object/TLS symbols, not just implementation details.

Key ABI data structures visible here include `ustctl_consumer_channel`, `ustctl_consumer_stream`, `ustctl_consumer_channel_attr`, `lttng_ust_object_data`, `lttng_ust_filter_bytecode`, `lttng_ust_event_exclusion`, `lttng_ust_context_attr`, and metadata/type-description structs such as `ustctl_type`, `ustctl_field`, and `ustctl_enum_entry`. The ring-buffer ABI is heavily represented through `channel`, `channel_backend`, `lttng_ust_lib_ring_buffer`, `lttng_ust_lib_ring_buffer_config`, callback tables, shared-memory references, and crash ABI layout fields.

The visible `ustctl.c` functions cover registration and consumer operations: receiving/replying to registration messages, channel/event/enum registration helpers, notification receive, tracer/perf-counter queries, stream/channel fd accessors, mmap/subbuffer sizing, snapshot/get/put subbuffer operations, timestamp/content/packet counters, and stream creation/destruction. The chunk ends mid-declaration at `ustctl_stream_close_wait_fd`, so later declarations and any additional ABI content are unavailable.

Integration role: this file is binary-tooling source, not runtime implementation. It likely acts as a reference ABI snapshot for LTTng-UST 2.11 on x86_64, useful for detecting incompatible changes in exported symbols, struct layouts, enum values, and function signatures.

Risks and study notes: the ABI is architecture-, compiler-, libc-, and header-version-sensitive; offsets, padding, enum underlying types, pointer sizes, and flexible-array layouts must be treated as exact. Many reserved `padding` fields are part of ABI stability. Socket and fd-transfer APIs expose ownership/lifetime risks, especially around `shm_fd`, `wait_fd`, `wakeup_fd`, and duplicated object data. Flexible-array members such as filter bytecode data and exclusion names depend on external length validation. The broad global symbol export set may make internal refactors ABI-breaking unless symbol visibility is controlled.

### Chunk 2: `chunk-0f23a6af287a-00002-of-00002`

## `sources/lttng-ust/extras/abi/2.11/x86_64-pc-linux-gnu/liblttng-ust-ctl.so.4.xml`

**Purpose:** Partial ABI corpus for `liblttng-ust-ctl.so.4` on `x86_64-pc-linux-gnu`. This chunk records exported C ABI symbols, type layouts, struct/union sizes, enum values, globals, and function signatures across LTTng UST control, communication, ring-buffer, shared-memory, clock/getcpu, and signal-safe snprintf support code.

**Important symbols/configuration:**
- `ustctl_*` exports in `liblttng-ust-ctl/ustctl.c` cover session lifecycle, channel/event/context creation, enable/disable, filters/exclusions, tracepoint listing, metadata writes, object duplication/release, and channel/stream transfer between session daemon, consumer, and UST.
- `ustcomm_ust_msg` and `ustcomm_ust_reply` are protocol structs with fixed padding and tagged anonymous unions. Their layouts are ABI-critical: `ustcomm_ust_msg` is 4896 bits, `ustcomm_ust_reply` is 2592 bits.
- Socket/IPC helpers include `ustcomm_connect_unix_sock`, `ustcomm_send_unix_sock`, `ustcomm_recv_unix_sock`, FD passing helpers, app command send/reply functions, and registration helpers for events, enums, and channels.
- FD tracker exports include init/fixup/lock/unlock plus safe close APIs: `lttng_ust_safe_close_fd`, `lttng_ust_safe_fclose_stream`, and `lttng_ust_safe_closefrom_fd`.
- Core UST exports include transport lookup/register/unregister, enum lookup by descriptor, dummy context callbacks, and app-context name detection.
- Dynamic type support exposes `dt_var_fields[12]`, `lttng_ust_dynamic_type_field`, `lttng_ust_dynamic_type_choices`, and `lttng_ust_dynamic_type_tag_field`.
- Ring-buffer client variants expose callback globals and init/exit functions for metadata, discard, discard-rt, overwrite, and overwrite-rt clients.
- Clock/getcpu override points expose global callback state: `lttng_trace_clock`, `lttng_get_cpu`, and setters such as `lttng_ust_trace_clock_set_read64_cb` and `lttng_ust_getcpu_override`.
- Ring-buffer backend/frontend exports cover channel creation/destruction, shared-memory handle creation, stream attachment, read/open/snapshot/subbuffer operations, slow-path reserve/switch/deliver operations, and TLS/signal initialization.
- Shared-memory exports include object table creation/allocation/append/destruction plus `zalloc_shm` and `align_shm`.
- Signal-safe formatting support exports `ust_safe_snprintf`, `ust_safe_vsnprintf`, `ust_safe_vfprintf`, `ust_safe_fflush`, `__sflush`, `__sfvwrite`, `__swsetup`, `ust_safe_mbrtowc`, `patient_write`, and `patient_send`.

**Dependencies and ABI surface:**
- The XML depends on LTTng headers such as `ust-comm.h`, `lttng/ust-abi.h`, `lttng/ust-events.h`, ring-buffer headers, and local snprintf headers.
- It embeds glibc/system ABI types including `_IO_FILE`, `FILE`, `fpos_t`, `mbstate_t`, `__va_list_tag`, and integer typedefs.
- Many signatures use raw Unix descriptors, shared-memory handles, callback function pointers, `size_t`, `uint32_t`, `uint64_t`, and flexible/variable-size protocol data.
- `address-size='64'` and the `x86_64-pc-linux-gnu` path make this corpus architecture and libc-layout specific.

**Integration role:**
- This file is a binary ABI reference, likely used to compare exported symbol and type compatibility for LTTng UST 2.11.
- It ties high-level UST control APIs to lower-level Unix socket IPC, FD transfer, ring-buffer shared memory, and metadata/event registration.
- The ring-buffer and shm symbols show that the control library ABI exposes implementation-relevant primitives, not only a narrow public facade.

**Risks:**
- Struct layout changes, padding changes, enum value changes, or callback signature changes would be ABI-breaking for consumers relying on this corpus.
- Protocol structs with anonymous unions and fixed padding are especially sensitive to compiler, architecture, and header drift.
- Publicly visible internal-looking symbols such as `__sflush`, `__sfvwrite`, `channel_create`, and ring-buffer slow paths increase the compatibility burden.
- FD and shm APIs carry ownership/lifetime risk: many functions pass raw `int` FDs, `void *`, and output pointers.
- Clock/getcpu globals and override callbacks require careful initialization ordering.
- Embedded glibc types make this ABI snapshot unsuitable as a portable description across libc versions or non-x86_64 targets.

**Study notes:**
- Read this as ABI metadata, not implementation logic: line numbers point back to source files, but behavior is only inferable from signatures and layouts shown here.
- Start with the protocol structs `ustcomm_ust_msg` / `ustcomm_ust_reply`, then trace how `ustctl_*` calls map to `ustcomm_*` socket helpers.
- For binary compatibility review, focus on exported symbol names, parameter/return types, global variables, struct sizes, member offsets, and enum values.
- For runtime architecture, the visible path is: UST control APIs create/register tracing objects, communicate over Unix sockets and FD passing, then connect consumers to shared-memory ring buffers.
