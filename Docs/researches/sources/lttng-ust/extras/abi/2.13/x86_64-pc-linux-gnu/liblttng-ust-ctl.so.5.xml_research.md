# Research: sources/lttng-ust/extras/abi/2.13/x86_64-pc-linux-gnu/liblttng-ust-ctl.so.5.xml

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/lttng-ust/extras/abi/2.13/x86_64-pc-linux-gnu/liblttng-ust-ctl.so.5.xml`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/lttng-ust/extras/abi/2.13/x86_64-pc-linux-gnu/liblttng-ust-ctl.so.5.xml/chunk-bbebd16848db-00001-of-00002_research.md` |
| 2 | 262144-344180 | `Docs/researches/chunks/sources/lttng-ust/extras/abi/2.13/x86_64-pc-linux-gnu/liblttng-ust-ctl.so.5.xml/chunk-bbebd16848db-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-bbebd16848db-00001-of-00002`

## `sources/lttng-ust/extras/abi/2.13/x86_64-pc-linux-gnu/liblttng-ust-ctl.so.5.xml`

This is a libabigail-style ABI corpus for `liblttng-ust-ctl.so.5` on `elf-amd-x86_64`, generated from `src/lib/lttng-ust-ctl/ustctl.c` and related headers. It records exported ELF symbols, needed shared-library dependencies, C type layouts, enum values, struct/union sizes, pointer types, and visible function prototypes. This chunk is metadata, not executable implementation; function bodies are not present.

Important exported control API symbols include session/channel/stream lifecycle operations (`lttng_ust_ctl_create_session`, `create_channel`, `create_stream`, destroy/enable/disable/start/stop), buffer accessors (`get_next_subbuf`, `put_next_subbuf`, mmap/packet/content/timestamp/sequence accessors, snapshot/flush/clear), registration protocol helpers (`recv_reg_msg`, `recv_register_*`, `reply_register_*`, `register_done`), tracepoint listing, metadata writing, event/filter/capture/exclusion setup, and counter APIs. The visible function declarations near the end focus on counters: `lttng_ust_ctl_create_counter`, counter object-data creation/sending, destroy, read, aggregate, and clear. `lttng_ust_ctl_regenerate_statedump` begins but is truncated in this chunk.

Key ABI data structures visible here include `lttng_ust_ctl_consumer_channel`, `lttng_ust_ctl_consumer_stream`, `lttng_ust_ctl_daemon_counter`, `lttng_ust_ctl_counter_attr`, public ABI payloads such as `lttng_ust_abi_object_data`, `lttng_ust_abi_event`, `lttng_ust_abi_event_notifier`, filter/capture bytecode records, tracepoint/field iterators, and context attributes. Ring-buffer and shared-memory layouts are heavily represented: `lttng_ust_ring_buffer`, `lttng_ust_ring_buffer_channel`, `channel_backend`, `shm_object`, `shm_ref`, `lttng_crash_abi`, and counter shared-memory objects. These layouts are ABI-sensitive because offsets, sizes, flexible arrays, padding fields, and enum numeric values are recorded explicitly.

Runtime ELF dependencies recorded are `liblttng-ust-common.so.1`, `librt.so.1`, `libdl.so.2`, `libnuma.so.1`, `libpthread.so.0`, `libc.so.6`, and `ld-linux-x86-64.so.2`. Source/header dependencies visible in type metadata include `include/lttng/ust-ctl.h`, `include/lttng/ust-abi.h`, `include/lttng/ust-events.h`, ring-buffer headers under `src/common/ringbuffer`, counter headers under `src/common/counter`, `src/common/events.h`, `src/common/ust-context-provider.h`, and URCU list/hlist headers.

Integration role: this file appears to be an ABI reference artifact for the LTTng UST control library. It can be used to compare future builds against the 2.13 x86_64 ABI, detect exported symbol changes, and catch binary-incompatible changes in public or consumed internal layouts. The control library bridges session daemon/control-plane logic with UST runtime objects through sockets, file descriptors, shared memory, ring buffers, counters, filters, captures, contexts, and metadata channels.

Risks and study notes: treat this as architecture- and toolchain-specific; it records x86_64 sizes and system header typedefs from the build environment. Many structs include explicit padding and fixed-size name buffers, so small field changes can become ABI breaks. Several records carry raw pointers, file descriptors, flexible arrays, and ownership fields, which are especially sensitive in IPC/shared-memory protocols. The visible chunk is incomplete, so do not assume the full function-declaration set or all types are covered without chunk 2.

### Chunk 2: `chunk-bbebd16848db-00002-of-00002`

## `sources/lttng-ust/extras/abi/2.13/x86_64-pc-linux-gnu/liblttng-ust-ctl.so.5.xml`

**Purpose:** Partial ABI corpus XML for `liblttng-ust-ctl.so.5` on `x86_64-pc-linux-gnu`, generated from LTTng-UST 2.13 sources. This chunk records exported function declarations, function pointer types, and a few exported variables relevant to UST control, consumer ring-buffer access, metadata transport, registration handling, and logging.

**Important symbols/configuration:** The visible exported API is dominated by `lttng_ust_ctl_*` functions from `src/lib/lttng-ust-ctl/ustctl.c`. Major groups include session/object lifecycle (`create_session`, `release_handle`, `release_object`, `start_session`, `stop_session`), event/channel/context setup (`create_event`, `add_context`, `set_filter`, `set_capture`, `set_exclusion`, `create_event_notifier*`), tracepoint discovery (`tracepoint_list*`, `tracepoint_field_list*`), consumer/channel/stream transfer (`send_channel_to_ust`, `send_stream_to_ust`, `recv_*_from_consumer`, `send_*_to_sessiond`), metadata writes, stream/channel FD accessors and closers, mmap/subbuffer operations, snapshot operations, packet metadata queries, and registration-message receive/reply helpers.

The ABI also exposes callback/function types for ring-buffer and counter internals, including `lib_counter*` operations, `lttng_ust_channel_buffer*` creation/destruction, ring-buffer commit/write callbacks, and context/probe callbacks. Exported variables visible here are `lib_ring_buffer_nesting`, `lttng_ust_log_level`, and `lttng_ust_log_critical_action`.

**Dependencies:** The XML references many LTTng internal ABI types by `type-id`, including `lttng_ust_abi_object_data`, `lttng_ust_abi_event`, `lttng_ust_abi_filter_bytecode`, `lttng_ust_ctl_consumer_channel`, `lttng_ust_ctl_consumer_stream`, `lttng_ust_ring_buffer*`, `lttng_ust_shm_handle`, `lib_counter`, and standard C/POSIX scalar types such as `int`, `size_t`, `ssize_t`, `uint32_t`, `uint64_t`, `int64_t`, `bool`, pointers, and `unsigned long`.

**Integration role:** This file is ABI/binary-tooling input rather than runtime source. It can be used by ABI comparison tools to detect symbol, type, parameter, return-type, visibility, or exported-variable changes for the LTTng-UST control shared library. The visible API sits at the boundary between session daemon/control logic, UST applications, consumer streams, shared-memory ring buffers, and metadata/event registration.

**Risks:** ABI stability is sensitive here: changing argument order, pointer depth, integer width, return type, symbol visibility, or exported variable type would be a binary compatibility concern. Many APIs pass ownership-like out parameters such as `lttng_ust_abi_object_data**`, `char**`, `lttng_ust_ctl_field**`, and `lttng_ust_ctl_enum_entry**`; callers need the matching source/header contract to understand allocation and release responsibilities. Socket/file-descriptor APIs also imply lifecycle risks around duplicated, transferred, or closed FDs, but this XML does not show implementation behavior.

**Study notes:** Treat the line/filepath metadata as traceability back to `ustctl.c`, not as implementation. For ABI review, group changes by exported symbol family: control/session operations, registration protocol, consumer stream operations, ring-buffer accessors, and globals. The chunk is partial, so earlier type definitions and preceding symbols must be consulted before drawing conclusions about struct layout or complete library surface.
