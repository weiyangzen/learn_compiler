# Research: sources/lttng-ust/src/lib/lttng-ust/lttng-bytecode-interpreter.c

Source group: `group-007374-75be81d6836a`
Grouped report: `Docs/researches/groups/group-007374-75be81d6836a_research.md`

## `sources/lttng-ust/src/lib/lttng-ust/lttng-bytecode-interpreter.c`
- Purpose: runtime executor for LTTng UST filter/capture bytecode. It evaluates stack-based ops against event payload/context data and returns filter accept/reject or a captured value.
- Important symbols: `lttng_bytecode_interpret`, `lttng_bytecode_interpret_error`, `context_get_index`, `dynamic_get_index`, `dynamic_load_field`, `lttng_bytecode_interpret_format_output`, `stack_strcmp`, `stack_star_glob_match`. The `START_OP`/`OP`/`PO` macros build either a switch interpreter or computed-goto dispatch table.
- Dependencies: `lttng-bytecode.h` stack/register/object types; `lttng/ust-events.h` type metadata; `events.h` runtime/context/event structures; `strutils_star_glob_match`; endian helpers `lttng_ust_bswap_*`; RCU access to `*ust_bytecode->pctx`.
- Integration role: consumes bytecode already relocated/validated/specialized by companion files. `lttng_ust_interpret_event_filter` walks linked filter runtimes on an event and stops on first accept.
- Risks: many ops intentionally unsupported (`MUL`, `DIV`, `PLUS`, etc.); nested structs/variants are rejected; blobs in context are unsupported; capture output relies on pointer/object metadata being preserved correctly; unspecialized field loads with reverse byte order fall back to `dynamic_load_field`, but specialized fast-path loads skip byte swapping and therefore depend on specialization decisions.
- Study notes: string handling distinguishes plain literals, glob literals, and runtime strings; `parse_char` treats `*` as wildcard only for plain literals; filter `RETURN` accepts numeric truthiness, while capture `RETURN` allows `DOUBLE/STRING/PTR` and later formats them into `lttng_interpreter_output`.
