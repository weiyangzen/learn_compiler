# Research: sources/lttng-ust/src/lib/lttng-ust/lttng-context-pthread-id.c

Source group: `group-007374-75be81d6836a`
Grouped report: `Docs/researches/groups/group-007374-75be81d6836a_research.md`

## `sources/lttng-ust/src/lib/lttng-ust/lttng-context-pthread-id.c`
- Purpose: exposes `pthread_self()` as a context field.
- Important symbols: `pthread_id_record`, `pthread_id_get_value`, static `ctx_field`, `lttng_add_pthread_id_to_ctx`.
- Dependencies: pthread API; ring-buffer context APIs.
- Integration role: lightweight built-in context for tracing userspace thread library identity.
- Risks: `pthread_t` is cast to `unsigned long`, so portability depends on platform representation fitting that cast.
- Study notes: metadata declares base-10 integer with width `sizeof(unsigned long)`.
