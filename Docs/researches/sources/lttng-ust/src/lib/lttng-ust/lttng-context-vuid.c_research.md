# Research: sources/lttng-ust/src/lib/lttng-ust/lttng-context-vuid.c

Source group: `group-007375-3a45787d8486`
Grouped report: `Docs/researches/groups/group-007375-3a45787d8486_research.md`

## `sources/lttng-ust/src/lib/lttng-ust/lttng-context-vuid.c`
- Purpose: implements the `vuid` trace context field, representing the namespaced real user ID for UST events.
- Important symbols: `cached_vuid` caches `getuid()` results; `get_vuid()` lazily populates it with `CMM_LOAD_SHARED`/`CMM_STORE_SHARED`; `lttng_context_vuid_reset()` invalidates the cache after UID-changing operations; `vuid_get_size`, `vuid_record`, and `vuid_get_value` are the context callbacks wired into `ctx_field`.
- Configuration/type details: the static field descriptor uses `lttng_ust_static_event_field("vuid", ...)` with integer width/alignment derived from `uid_t`, so emitted metadata follows the platform ABI.
- Dependencies: relies on ring-buffer context APIs (`event_write`, alignment helpers), tracer field/type macros, and `common/creds.h` for `INVALID_UID`.
- Integration role: `lttng_add_vuid_to_ctx()` is the public hook used by context initialization and ABI context attachment paths; duplicate insertion is rejected via `lttng_find_context`.
- Risks: cache correctness depends on external reset calls after `setuid`/`setreuid`/`setresuid`; if a credential-changing path is missed, events can report stale values.
- Study notes: this file is one instance of a repeated context-field pattern; compare it with `veuid`/`vsuid`/group-ID variants to understand the full credential-context family.
