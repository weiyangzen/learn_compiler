# Research: sources/lttng-modules/src/lttng-kprobes.c

Source group: `group-007308-be8d16c6f383`
Grouped report: `Docs/researches/groups/group-007308-be8d16c6f383_research.md`

## `sources/lttng-modules/src/lttng-kprobes.c`
Purpose: implements kprobe-backed LTTng events.

Important symbols/configuration: `lttng_kprobes_event_handler_pre()` is the runtime probe callback; `lttng_kprobes_init_event()` synthesizes a temporary `lttng_kernel_event_desc` and binds `tp_class`; `_lttng_kprobes_register()` populates and registers a kernel `struct kprobe`.

Dependencies: kernel kprobes API, tracker lookups from sessions, ring buffer event write path, notifier send path, counter hit path, and `wrapper_vmalloc_sync_mappings()` before registration.

Integration role: used by `lttng-events.c` when an event enabler requests `LTTNG_KERNEL_ABI_KPROBE`. The handler dispatches uniformly based on event kind: recorder writes payload, notifier sends notification, counter increments.

Risks: handler runs in probe context, so only non-blocking/minimal work is safe; path filtering via PID/UID/GID trackers is duplicated per hit and must stay cheap; event descriptions are dynamically allocated and must be freed with matching private cleanup.

Study notes: payload is only the probed instruction pointer (`ip` field), so semantic richness comes from probe placement rather than argument decoding.
