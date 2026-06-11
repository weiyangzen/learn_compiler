# Research: sources/lttng-ust/src/lib/lttng-ust/lttng-bytecode-specialize.c

Source group: `group-007374-75be81d6836a`
Grouped report: `Docs/researches/groups/group-007374-75be81d6836a_research.md`

## `sources/lttng-ust/src/lib/lttng-ust/lttng-bytecode-specialize.c`
- Purpose: post-validation rewrite pass that turns generic bytecode into faster, type-specific instructions and materializes lookup metadata into `runtime->data`.
- Important symbols: `bytecode_reserve_data`, `bytecode_push_data`, `specialize_load_field`, `specialize_get_index`, `specialize_context_lookup`, `specialize_app_context_lookup`, `specialize_payload_lookup`, `specialize_load_object`, `lttng_bytecode_specialize`.
- Dependencies: event/context type introspection from `lttng/ust-events.h`; runtime scratch storage from `struct bytecode_runtime`; app-context insertion via `lttng_ust_add_app_context_to_ctx_rcu`; alignment helpers and allocation utilities.
- Integration role: bridges generic symbolic bytecode and the interpreter’s fast paths. It rewrites `GET_SYMBOL` into `GET_INDEX_U16`, `LOAD_FIELD` into typed `LOAD_FIELD_*`, and comparator ops into typed variants when stack types are known.
- Risks: root-index lookup is still rejected for `LOAD_ROOT_*` in `specialize_get_index`; nested structs/variants remain unsupported; byte-order specialization only picks direct typed loads when `rev_bo` is false, otherwise the interpreter must use the generic load path; app-context specialization mutates the context set as a side effect.
- Study notes: `runtime->data` stores `bytecode_get_index_data` records referenced by rewritten index ops. The vstack here is type-only analysis, not value execution.
