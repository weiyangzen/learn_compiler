# Research: sources/lttng-ust/src/lib/lttng-ust/lttng-context-cpu-id.c

Source group: `group-007374-75be81d6836a`
Grouped report: `Docs/researches/groups/group-007374-75be81d6836a_research.md`

## `sources/lttng-ust/src/lib/lttng-ust/lttng-context-cpu-id.c`
- Purpose: adds a `cpu_id` context reporting the current CPU.
- Important symbols: `cpu_id_get_size`, `cpu_id_record`, `cpu_id_get_value`, static `ctx_field`, `lttng_add_cpu_id_to_ctx`.
- Dependencies: `common/getcpu.h` for `lttng_ust_get_cpu`; ring-buffer context APIs.
- Integration role: simple built-in numeric context consumable in metadata, event recording, and bytecode filters.
- Risks: file comment explicitly notes the value is statistical because threads may migrate during probe execution.
- Study notes: encoded as signed `int` in metadata and returned as `s64` for context value.
