# Research: sources/lttng-ust/src/lib/lttng-ust/lttng-ust-abi.c

Source group: `group-007375-3a45787d8486`
Grouped report: `Docs/researches/groups/group-007375-3a45787d8486_research.md`

## `sources/lttng-ust/src/lib/lttng-ust/lttng-ust-abi.c`
- Purpose: implements the userspace control ABI exposed to `lttng-sessiond`, including object-descriptor management and command dispatch for sessions, channels, counters, enablers, tracepoint iterators, and notifier groups.
- Important symbols: the `objd_table` and helpers (`objd_alloc`, `_objd_get`, `objd_ref`, `lttng_ust_abi_objd_unref`) form a small refcounted object-descriptor runtime; each object type installs `struct lttng_ust_abi_objd_ops` with `cmd` and optional `release`.
- ABI parsing: `copy_abi_struct()` supports backward/forward-compatible struct sizing with zero-padding validation; many commands validate variable-length payloads before copying into internal structs.
- Dependencies: dispatches into session/event/context/probe code, ring-buffer and counter backends, string utilities for star-glob detection, and UST ABI structure definitions from public headers.
- Integration role: converts control-plane socket messages into internal operations such as creating sessions/channels/counters, attaching contexts, enabling/disabling enablers, and enumerating tracepoints/fields.
- Risks: object lifetime is subtle. Many child objects hold references to parents through objd refs, and release handlers only drop those references rather than directly destroying shared structures. Payload-length validation is extensive because malformed sessiond input would otherwise corrupt state.
- Study notes: the main conceptual map is `root handle -> session/event-notifier group -> channel/counter -> enabler -> runtime event`. Counter/event-notifier support is woven into the same objd framework rather than being a separate subsystem.
