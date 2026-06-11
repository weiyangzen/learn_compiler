# Research: sources/lttng-ust/src/lib/lttng-ust/lttng-context-provider.c

Source group: `group-007374-75be81d6836a`
Grouped report: `Docs/researches/groups/group-007374-75be81d6836a_research.md`

## `sources/lttng-ust/src/lib/lttng-ust/lttng-context-provider.c`
- Purpose: registry and glue layer for application-defined `$app.*` context providers.
- Important symbols: `struct lttng_ust_registered_context_provider`, `lookup_provider_by_name`, `lttng_ust_context_provider_register`, `lttng_ust_context_provider_unregister`, `lttng_ust_add_app_context_to_ctx_rcu`, `app_context_destroy`.
- Dependencies: hash table via `cds_hlist_*` and `jhash`; UST global lock; dummy provider callbacks; session/event-notifier provider registration hooks.
- Integration role: lets external providers register callbacks, then materializes app contexts into `struct lttng_ust_ctx` as dynamic-typed fields. Bytecode specialization/linking relies on this for `$app.*` lookups.
- Risks: provider matching uses prefix before first `:` and `strncmp` with provider name length semantics, so naming discipline matters; contexts may be added even when provider is absent, yielding dummy behavior until provider registers.
- Study notes: all provider names must start with `$app.` and cannot themselves contain `:`; added app contexts use a shared `lttng_ust_type_dynamic` descriptor.
