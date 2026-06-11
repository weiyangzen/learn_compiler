# Research: sources/lttng-ust/src/lib/lttng-ust/lttng-context-ip.c

Source group: `group-007374-75be81d6836a`
Grouped report: `Docs/researches/groups/group-007374-75be81d6836a_research.md`

## `sources/lttng-ust/src/lib/lttng-ust/lttng-context-ip.c`
- Purpose: records instruction pointer from the probe context.
- Important symbols: `ip_record`, `ip_get_value`, static `ctx_field`, `lttng_add_ip_to_ctx`.
- Dependencies: `probe_ctx->ip`; ring-buffer context APIs.
- Integration role: built-in context exposing probe call-site address as integer metadata.
- Risks: pointer width/signedness are architecture-dependent; consumers must treat this as an address, not a stable symbolized value.
- Study notes: recording writes raw `void *`, while `get_value` casts to `unsigned long`.
