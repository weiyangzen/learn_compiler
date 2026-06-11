# Research: sources/lttng-ust/extras/abi/2.10/x86_64-pc-linux-gnu/liblttng-ust-ctl.so.4.xml

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/lttng-ust/extras/abi/2.10/x86_64-pc-linux-gnu/liblttng-ust-ctl.so.4.xml`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/lttng-ust/extras/abi/2.10/x86_64-pc-linux-gnu/liblttng-ust-ctl.so.4.xml/chunk-619b9badce5a-00001-of-00002_research.md` |
| 2 | 262144-455294 | `Docs/researches/chunks/sources/lttng-ust/extras/abi/2.10/x86_64-pc-linux-gnu/liblttng-ust-ctl.so.4.xml/chunk-619b9badce5a-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-619b9badce5a-00001-of-00002`

## `sources/lttng-ust/extras/abi/2.10/x86_64-pc-linux-gnu/liblttng-ust-ctl.so.4.xml`

**Purpose:** Generated ABI corpus for `liblttng-ust-ctl.so.4` on `elf-amd-x86_64`. It records ELF dependencies, exported function/variable symbols, and C ABI type/function declarations from `liblttng-ust-ctl/ustctl.c` and related headers. This is ABI/binary-tooling data, likely intended for compatibility checking.

**Dependencies:** The shared object needs `librt.so.1`, `libdl.so.2`, `liburcu-bp.so.6`, `liburcu-cds.so.6`, `libpthread.so.0`, `libc.so.6`, and `ld-linux-x86-64.so.2`. The ABI also embeds source references to LTTng headers, libringbuffer headers, URCU headers, glibc headers, and GCC stddef/stdint headers.

**Important symbols/configuration:** Exported APIs include `ustctl_*` session/channel/event/stream/control functions, `ustcomm_*` Unix socket and fd-passing helpers, ring-buffer APIs such as `lib_ring_buffer_*`, channel backend functions, transport registration functions, clock/getcpu/fd-tracker helpers, and safe stdio/string helpers. Exported variables include `__num_possible_cpus`, `lib_ring_buffer_nesting` TLS, `lttng_client_callbacks_*`, `lttng_get_cpu`, `lttng_trace_clock`, `ust_loglevel`, and `dt_var_fields`.

**ABI types visible:** Key control/metadata types include `ustctl_consumer_channel`, `ustctl_consumer_stream`, `ustctl_consumer_channel_attr`, `ustctl_field`, `ustctl_type`, `ustctl_enum_entry`, `lttng_ust_object_data`, `lttng_ust_event`, `lttng_ust_filter_bytecode`, and context/tracepoint iterator structs. Ring-buffer/shared-memory types include `channel`, `channel_backend`, `lttng_ust_lib_ring_buffer`, `lttng_ust_lib_ring_buffer_config`, `lttng_ust_shm_handle`, `shm_object_table`, `shm_object`, `shm_ref`, backend pages/counts/subbuffers, and crash ABI layout structs.

**Integration role:** This file ties the UST control library to the LTTng session daemon/consumer side through control calls, registration replies, notification receive paths, Unix sockets, fd transfer, mmap/shared-memory ring buffers, and metadata/event description structures. The visible function declarations show consumer stream operations for mmap base/length/read offsets, subbuffer get/put/snapshot, packet metadata reads, fd access/close helpers, and registration-message decoding.

**Risks:** ABI stability is highly sensitive here: struct sizes, field offsets, enum values, exported globals, TLS symbols, and function signatures are all part of the recorded surface. Several internal-looking helpers are globally visible, increasing accidental ABI exposure. The corpus is architecture/toolchain specific: x86_64 sizes, glibc/GCC include paths, and bitfield/layout details such as unusual offset values are not portable. Shared-memory references, flexible arrays, fd ownership fields, and socket/fd-passing APIs are especially risky for compatibility and resource-lifetime bugs.

**Study notes:** Treat this as a libabigail-style snapshot, not hand-authored source. Compare future builds against this file for changed symbols, changed struct layout, enum value drift, or removed exported variables. The chunk is partial: it ends mid-declaration at `ustctl_channel_close_wait_fd`, so later declarations in the same XML file are not visible here.

### Chunk 2: `chunk-619b9badce5a-00002-of-00002`

## `sources/lttng-ust/extras/abi/2.10/x86_64-pc-linux-gnu/liblttng-ust-ctl.so.4.xml`

This chunk is the tail of an ABI corpus for `liblttng-ust-ctl.so.4`, targeting 64-bit `x86_64-pc-linux-gnu`. It records exported C ABI surface, type layouts, function signatures, global variables, source locations, ELF symbol IDs, and compilation-unit origins. The file is ABI/binary-tooling input, not hand-written runtime logic.

Important ABI areas visible:

- `liblttng-ust-ctl/ustctl.c`: control-plane API for sessions, channels, streams, metadata, filters, exclusions, tracepoint lists, calibration, quiescence, object duplication/release, and communication with UST/sessiond.
- `liblttng-ust-comm/lttng-ust-comm.c`: Unix socket helpers, FD passing, app command/reply protocol, channel/stream receive, registration messages, event/enum/channel registration, socket timeouts, and `lttng_ust_strerror`.
- `lttng-ust-fd-tracker.c`: FD tracker lifecycle, lock/unlock, add/delete, safe close/fclose/closefrom callbacks.
- `liblttng-ust/ust-core.c`: transport registry, enum lookup, dummy context callbacks, app-context detection.
- `getenv.c`, `lttng-clock.c`, `lttng-getcpu.c`: exported initialization/override hooks for environment access, trace clock callbacks, and CPU lookup.
- Ring buffer clients: discard/overwrite/metadata variants expose callback pointer globals plus init/exit functions.
- `libringbuffer`: backend/frontend/shared-memory APIs for channel creation, stream handles, buffer reset/read/snapshot/sub-buffer operations, delivery slow paths, shared memory object tables, and CPU count initialization.
- `snprintf`: bundled signal-safe formatting support exposes `ust_safe_snprintf`, `ust_safe_vsnprintf`, `ust_safe_vfprintf`, `ust_safe_fflush`, `__sfvwrite`, `__swsetup`, `ust_safe_mbrtowc`, `patient_write`, and `patient_send`.

Key ABI data structures include `ustcomm_ust_msg`, `ustcomm_ust_reply`, `lttng_ust_channel`, `lttng_ust_stream`, `lttng_ust_context`, `lttng_transport`, `lttng_enum`, ring-buffer callback structs, trace-clock callback tables, custom `LTTNG_UST_LFILE`, `__lttng_ust_suio`, and embedded glibc types such as `_IO_FILE`, `fpos_t`, `mbstate_t`, and `__va_list_tag`.

Dependencies visible in the ABI are LTTng UST internal headers, Unix sockets and file descriptors, shared memory/ring-buffer primitives, C99, glibc stdio/locale/varargs types, and architecture-specific pointer/integer layout assumptions. Many APIs pass opaque internal pointers such as `lttng_ust_shm_handle*`, `channel*`, `lttng_ust_lib_ring_buffer*`, and `lttng_ust_object_data*`.

Integration role: this XML is suitable as an ABI baseline for detecting incompatible changes to exported symbols, function signatures, structure sizes, field offsets, enum values, and global variables. It bridges source-level declarations back to binary symbols through `elf-symbol-id`, `visibility='default'`, and source `filepath`/`line` metadata.

Risks and study notes:

- The chunk starts mid-`ustctl.c`; earlier type definitions and symbols are unavailable here.
- Struct sizes and offsets are ABI-sensitive; changing padding, unions, callback pointer order, or integer widths would affect consumers.
- Several globals are exported, including callback pointer globals and state variables like `lttng_trace_clock`, `lttng_get_cpu`, `lib_ring_buffer_nesting`, `__num_possible_cpus`, and `ust_loglevel`.
- Embedded libc layout types make the ABI snapshot sensitive to toolchain/libc version and target architecture.
- FD-passing, shared-memory, and ring-buffer APIs have high integration risk because they combine kernel objects, memory-map sizes, callback tables, and cross-process protocol structs.
