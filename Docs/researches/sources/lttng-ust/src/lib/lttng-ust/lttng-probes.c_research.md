# Research: sources/lttng-ust/src/lib/lttng-ust/lttng-probes.c

Source group: `group-007375-3a45787d8486`
Grouped report: `Docs/researches/groups/group-007375-3a45787d8486_research.md`

## `sources/lttng-ust/src/lib/lttng-ust/lttng-probes.c`
- Purpose: maintains the registered probe-provider list and lazily integrates new providers into active sessions/event notifiers.
- Important symbols: `_probe_list` is the canonical registered-provider list; `lazy_probe_init` queues newly registered providers; `fixup_lazy_probes()` drains that queue and triggers `lttng_fix_pending_events()`.
- Validation: `check_provider_version()` enforces provider ABI compatibility; `check_event_provider()` validates that each event references the correct provider, that formatted event names fit `LTTNG_UST_ABI_SYM_NAME_LEN`, and that referenced event-class/field types come from compatible providers.
- Dependencies: depends on probe/session interaction functions from `lttng-events.c`, UST lock discipline from tracer core, `jhash`, and UST event/type descriptors.
- Integration role: `lttng_ust_probe_register()` is the entry point used when providers are loaded; if any session is active, lazy registration is forced immediately so matching events become available without waiting.
- Risks: provider ordering is pointer-address-based, so ordering is stable only within a process execution. Lazy registration reduces startup coupling but adds a second state (`lazy`) that unregister paths must handle correctly.
- Study notes: the tracepoint/field listing helpers are ABI-facing enumeration utilities, not tracing fast-path code; they flatten registered probe metadata into iterators consumed elsewhere.
