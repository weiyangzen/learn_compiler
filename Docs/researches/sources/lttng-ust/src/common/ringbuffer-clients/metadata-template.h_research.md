# Research: sources/lttng-ust/src/common/ringbuffer-clients/metadata-template.h

Source group: `group-007370-ce43764f8fbe`
Grouped report: `Docs/researches/groups/group-007370-ce43764f8fbe_research.md`

## `sources/lttng-ust/src/common/ringbuffer-clients/metadata-template.h`
- Specialized ring-buffer client template for metadata channels rather than event payloads.
- Defines metadata packet/header layouts, zero-sized record headers, fixed `RING_BUFFER_ALLOC_PER_CHANNEL` config, and channel ops for metadata packet creation, buffer begin/end, reserve/commit/write, availability, flush, and finalization checks.
- Important integration points are `client_buffer_begin()`/`client_buffer_end()` populating CTF metadata packet headers, `_channel_create()` using `lttng_ust_alloc_channel_buffer()` plus generic `channel_create()`, and transport registration through `lttng_transport_register()`.
- Risks/study notes: metadata uses no nested record header handling, only one buffer in availability calculations, and assumes packet-header writes fit within page constraints.
