# Research: sources/lttng-tools/src/bin/lttng/commands/remove_trigger.cpp

Source group: `group-007326-06ff03e7b4d4`
Grouped report: `Docs/researches/groups/group-007326-06ff03e7b4d4_research.md`

## `sources/lttng-tools/src/bin/lttng/commands/remove_trigger.cpp`
Purpose: removes a named trigger, optionally owned by a specific UID, with optional MI serialization of the removed trigger.

Important symbols/configuration:
- Argpar options: `--help`, `--list-options`, `--owner-uid`.
- `assign_string()` enforces single occurrence of string options.
- `cmd_remove_trigger()` parses args, defaults owner UID to `geteuid()`, lists all triggers, finds matching `(name, uid)`, unregisters it, and optionally serializes it with `lttng_trigger_mi_serialize`.

Dependencies:
- LTTng trigger APIs, MI writer, argpar utilities.

Integration role:
- Administrative trigger-management command complementing `list_triggers.cpp`.

Risks:
- If `strtol()` parsing of `--owner-uid` fails, code logs an error but does not immediately exit before continuing.
- Lookup is linear over all triggers; likely acceptable for CLI scale.
- As elsewhere, MI lifecycle is manually managed and coupled to error path correctness.

Study notes:
- Matching semantics are “name + owner uid”, not just name.
- Anonymous triggers are intentionally excluded from lookup/removal by name.
