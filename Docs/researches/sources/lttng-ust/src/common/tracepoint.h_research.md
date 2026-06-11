# Research: sources/lttng-ust/src/common/tracepoint.h

Source group: `group-007371-602a8cac89d3`
Grouped report: `Docs/researches/groups/group-007371-602a8cac89d3_research.md`

## `sources/lttng-ust/src/common/tracepoint.h`
- Purpose: internal declarations for tracepoint probe registration queueing and lifecycle hooks between `liblttng-ust-tracepoint` and `liblttng-ust`.
- Important symbols: `lttng_ust_tp_probe_register_queue_release`, `...unregister...`, `...prune_release_queue`, `lttng_ust_tp_init`, `lttng_ust_tp_exit`, and default loglevel macro.
- Dependencies/configuration: comments explicitly mark these symbols as ABI between internal libraries and intentionally not hidden/public API.
- Integration role: shared internal binary interface for dynamic tracepoint provider hookup.
- Risks: ABI-sensitive exported names; callers must match signatures exactly across shared objects.
- Study notes: small header, but the comment about ABI scope is the important part.
