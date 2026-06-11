# Research: sources/lttng-tools/src/bin/lttng/commands/add_trigger.cpp

Source group: `group-007325-e085861762a3`
Grouped report: `Docs/researches/groups/group-007325-e085861762a3_research.md`

## `sources/lttng-tools/src/bin/lttng/commands/add_trigger.cpp`
- Purpose: implements `cmd_add_trigger`, the CLI path for building and registering an `lttng_trigger` from `--condition` and one or more `--action` arguments, with optional trigger name and owner UID.
- Important symbols/configuration: large option ID enum reused across condition/action/event-rule parsers; `condition_descrs[]` and `action_descrs[]` dispatch subcommands by name; `parse_event_rule_res` carries both a created `lttng_event_rule` and capture descriptors; `add_trigger_options[]` is the top-level argpar schema.
- Dependencies: heavy use of `vendor/argpar`, dynamic pointer arrays, filter IR/AST (`filter_parser_ctx_create_from_filter_expression`, `ir_op_*` helpers), probe parsers (`parse_userspace_probe_opts`, local `parse_kernel_probe_opts`), and many liblttng condition/action/event-rule constructors and setters.
- Integration role: acts as the high-level translator from CLI grammar into liblttng control objects. It validates compatibility early, then hands finished trigger objects to `lttng_register_trigger_with_name()` or `_with_automatic_name()`, and optionally serializes them through MI output.
- Risks: parsing/validation logic is broad and duplicated across condition/action/event-rule families, so feature drift is likely; many branches abort on “should never happen” states; `parse_kernel_probe_opts()` reads `name[0]` before `name` is initialized in the symbol-only path, which is a concrete undefined-behavior risk; some typo/error strings (“event fule”) and mixed error-style paths suggest maintenance fragility.
- Study notes: the file is effectively a small parser framework. The most reusable pieces are `assign_event_rule_type`, loglevel parsing by domain, capture-expression lowering from filter IR to `lttng_event_expr`, and the generic session-action helper `handle_action_simple_session_with_policy()`.
