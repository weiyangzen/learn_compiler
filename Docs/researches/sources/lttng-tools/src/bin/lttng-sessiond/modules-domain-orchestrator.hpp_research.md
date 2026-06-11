# Research: sources/lttng-tools/src/bin/lttng-sessiond/modules-domain-orchestrator.hpp

Source group: `group-007320-fc6f6e1cc371`
Grouped report: `Docs/researches/groups/group-007320-fc6f6e1cc371_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/modules-domain-orchestrator.hpp`
- Purpose: declares the kernel/modules implementation of the generic `sessiond::domain_orchestrator` interface and the runtime helper types it owns.
- Important symbols: exception classes/macros (`kernel_event_already_exists`, `kernel_consumer_send_failure`, `LTTNG_THROW_KERNEL_*`) standardize module-specific failure reporting; `event_rule` wraps a kernel event fd plus a referenced `event_rule_configuration`.
- `stream_group` extends the generic `stream_group<lttng::file_descriptor>` with kernel-only state: tracer channel fd, referenced channel config, `_sent_to_consumer`, `_published_to_notification_thread`, `_monitored_for_hotplug`, and stored `event_rule`s. Nested `kernel_stream` adds per-stream `sent_to_consumer`.
- `metadata_stream_group` is separate from normal channels because metadata uses different tracer creation/open rules and only tracks a single `cpu 0` stream.
- `domain_orchestrator` members show integration points: `consumer_output_uptr` for consumer ownership, `hotplug_queue` for CPU hotplug notifications, `_stream_groups` keyed by `recording_channel_configuration*`, `_metadata_stream_group`, and `_active`.
- Interface surface: channel/event/context/tracker control, lifecycle (`start/stop/rotate/clear/open_packets`), snapshot recording, metadata/statedump regeneration, unsupported memory-reclamation APIs, stats queries, and `handle_stream_group_hotplug()`.
- Design assumption explicitly documented: config objects are the single source of truth and outlive the orchestrator, which is why the implementation stores references/pointers instead of copies.
- Risks: move/copy is broadly disabled, so ownership is intentionally singular; pointer-keyed lookup makes accidental config relocation or duplication a hard correctness boundary; several private helpers require the consumer socket lock to already be held, so call discipline matters.
- Study notes: this header is the best map of the modules runtime object graph before diving into the `.cpp`; especially note the distinction between “group sent to consumer” and “individual stream sent to consumer”.
