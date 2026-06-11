# Research: sources/lttng-ust/src/lib/lttng-ust/lttng-context.c

Source group: `group-007375-3a45787d8486`
Grouped report: `Docs/researches/groups/group-007375-3a45787d8486_research.md`

## `sources/lttng-ust/src/lib/lttng-ust/lttng-context.c`
- Purpose: owns UST context list management: lookup, append, RCU-safe replacement, provider callback rebinding, destruction, and default context population.
- Important symbols: `lttng_find_context`/`lttng_get_context_index` normalize optional `$ctx.` prefixes; `lttng_ust_context_add_field()` grows the context array; `get_type_max_align()` and `lttng_context_update()` compute per-context maximum alignment; `lttng_ust_context_append_rcu()` swaps whole context objects safely under RCU.
- Configuration/type details: alignment is derived from visible type kinds (`integer`, `enum`, `array`, `sequence`, `struct`, blobs, etc.); `largest_align` is stored in bytes after bit-based computation.
- Dependencies: uses `zmalloc`, URCU pointer/synchronize APIs, tracer type introspection helpers, and provider add-functions declared elsewhere (`lttng_add_vuid_to_ctx`, namespace contexts, procname, cpu id, etc.).
- Integration role: `lttng_context_init_all()` seeds every new session and event notifier group with the built-in context set; `lttng_ust_context_set_provider_rcu()` is the hot-swap path for app-context providers while tracing is live.
- Risks: metadata invariants are explicitly preserved by forbidding add/remove/type changes once tracing has started; only handler replacement is allowed. The RCU append path copies the whole context and can fail on allocation pressure.
- Study notes: the distinction between plain append and `*_rcu` append is central: ordinary setup happens before activation, while provider rebinding is designed for concurrent readers.
