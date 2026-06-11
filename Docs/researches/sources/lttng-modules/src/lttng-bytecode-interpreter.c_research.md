# Research: sources/lttng-modules/src/lttng-bytecode-interpreter.c

Source group: `group-007306-f884b64dcad6`
Grouped report: `Docs/researches/groups/group-007306-f884b64dcad6_research.md`

## `sources/lttng-modules/src/lttng-bytecode-interpreter.c`
- Purpose: executes LTTng filter/capture bytecode at event runtime, producing either accept/reject decisions or capture outputs.
- Important symbols/config:
  - `lttng_bytecode_interpret()` is the main VM; it uses either a switch loop or computed-goto dispatch depending on `INTERPRETER_USE_SWITCH`.
  - String helpers: `get_char()`, `parse_char()`, `stack_strcmp()`, `stack_star_glob_match()`.
  - Dynamic access helpers: `context_get_index()`, `dynamic_get_index()`, `dynamic_load_field()`, `lttng_bytecode_interpret_format_output()`.
  - Entry wrappers: `lttng_bytecode_interpret_error()` and `lttng_kernel_interpret_event_filter()`.
- Dependencies:
  - Runtime metadata/types from `lttng-bytecode.h` and `events-internal.h`.
  - String globbing via `strutils_star_glob_match_char_cb`.
  - User-memory reads rely on `lttng_access_ok`, `__copy_from_user_inatomic`, and `lttng_copy_from_user_check_nofault`.
- Integration role:
  - Consumes bytecode already validated/specialized elsewhere and runs it against event payload/context stack data plus probe context.
  - Bridges from VM register state to filter result enums or structured capture output.
  - Supports root/context/payload traversal plus dynamic field loading for composed types.
- Risks:
  - Many floating-point/double-related opcodes are hard-disabled with `BUG_ON(1)` or `-EINVAL`; correctness depends on earlier validation/specialization preventing those opcodes from reaching runtime.
  - Nested struct/variant handling is intentionally incomplete; several paths reject them at runtime.
  - User-string access is fault-tolerant by treating invalid access as end-of-string/zero, which is safe but can silently alter matching behavior.
  - Specialized fast-path loads like `BYTECODE_OP_LOAD_FIELD_S16/U32/...` bypass generic checks and assume prior specialization chose a safe form.
- Study notes:
  - The interpreter is stack-machine based, but it caches top registers in `ax`/`bx` for speed.
  - Generic traversal uses `REG_PTR` plus `LOAD_ROOT_*` / `LOAD_OBJECT`; specialization shrinks many operations into fixed fast paths.
  - For understanding runtime behavior, compare this file directly with `lttng-bytecode-specialize.c` and `lttng-bytecode-validator.c`.
