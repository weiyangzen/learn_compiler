# Research: sources/lttng-modules/src/lttng-ring-buffer-metadata-client.h

Source group: `group-007308-be8d16c6f383`
Grouped report: `Docs/researches/groups/group-007308-be8d16c6f383_research.md`

## `sources/lttng-modules/src/lttng-ring-buffer-metadata-client.h`
Purpose: transport template for streaming session metadata cache contents through a ring buffer.

Important symbols/configuration: `struct metadata_packet_header` matches TSDL/CTF metadata packet format; `client_buffer_begin()` stamps UUID and CTF version based on `session->priv->output_format`; `lttng_packet_avail_size()` supports incremental metadata output; record header size is zero because metadata is treated as raw packet payload.

Dependencies: session metadata cache, ring buffer API, transport registry, and output-format constants for CTF 1.8 vs CTF 2.

Integration role: the sink side for `lttng_metadata_output_channel()` in `lttng-events.c`. Session metadata cache is the channel private payload passed to `channel_create()`.

Risks: packet header fields are ABI-visible to readers; many packet metadata callbacks are unimplemented (`-ENOSYS`), so this transport assumes dedicated metadata-reading semantics; content/packet sizes are finalized in bits and must match reader expectations.

Study notes: unlike normal event channels, metadata packets do not use event headers at all. The important bridge is session metadata cache -> ring buffer packet.
