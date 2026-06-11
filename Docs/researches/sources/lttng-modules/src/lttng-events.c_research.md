# Research: sources/lttng-modules/src/lttng-events.c

Source group: `group-007308-be8d16c6f383`
Grouped report: `Docs/researches/groups/group-007308-be8d16c6f383_research.md`

## `sources/lttng-modules/src/lttng-events.c`
Purpose: core session/event registry and lifecycle manager for LTTng kernel tracing. It owns global lists for sessions, event notifier groups, buffer transports, and counter transports, and coordinates creation, enable/disable, metadata emission, teardown, and module init/exit.

Important symbols/configuration: `sessions_mutex` serializes almost all registry state; `lttng_session_create/destroy/enable/disable()`, `lttng_channel_buffer_create()`, `lttng_kernel_event_create()` are the main object factories; `lttng_sync_event_list()` applies enablers to concrete events; `lttng_metadata_output_channel()` streams cached metadata into the metadata ring buffer; `LTTNG_KERNEL_ABI_SESSION_OUTPUT_FORMAT_CTF_1_8` vs `CTF_2` controls metadata writers; per-type slab caches back recorder/counter/notifier event objects.

Dependencies: pulls in metadata generators (`metadata-ctf-1-8.h`, `metadata-ctf-2.h`, `lttng-metadata-print.h`), syscall registration, probe backends (`kprobes`, `kretprobes`, `uprobes`), transport abstractions, counter backends, ring buffer front/backends, and many kernel wrappers for version portability.

Integration role: this is the hub that connects user-facing ABI objects to transport implementations and probe descriptors. Enablers are policy objects; concrete events are created lazily from probe descriptors or syscall tables and then registered/unregistered with the relevant instrumentation backend.

Risks: heavy reliance on `sessions_mutex` makes lock ordering and long critical sections important; partial failures during event creation/metadata statedump must leave no leaked module refs or half-linked events; enable/disable behavior differs by instrumentation (`uprobes` explicit, lazy sync for tracepoints/syscalls/kprobes/kretprobes); ID exhaustion and counter-key coalescing paths are easy bug surfaces.

Study notes: follow the object graph first: session -> channel -> event/enabler -> transport/probe. The lazy sync path (`lttng_event_enabler_ref_events()` -> `lttng_sync_event_list()`) is the key control flow for understanding how requested events become active registrations.
