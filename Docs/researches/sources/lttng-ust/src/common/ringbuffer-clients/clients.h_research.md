# Research: sources/lttng-ust/src/common/ringbuffer-clients/clients.h

Source group: `group-007370-ce43764f8fbe`
Grouped report: `Docs/researches/groups/group-007370-ce43764f8fbe_research.md`

## `sources/lttng-ust/src/common/ringbuffer-clients/clients.h`
- Declares the transport-client registration surface and extends the generic ring-buffer callback table with packet-introspection helpers.
- Main type is `struct lttng_ust_client_lib_ring_buffer_client_cb`, which adds packet/timestamp/stream/discarded-event/packet-create callbacks atop `struct lttng_ust_ring_buffer_client_cb`.
- Also declares all init/exit/TLS-allocation entry points for metadata, overwrite, and discard client variants.
- Integration role is between concrete client templates and the generic tracer/ring-buffer registration machinery.
