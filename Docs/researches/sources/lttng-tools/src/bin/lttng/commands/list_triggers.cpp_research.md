# Research: sources/lttng-tools/src/bin/lttng/commands/list_triggers.cpp

Source group: `group-007326-06ff03e7b4d4`
Grouped report: `Docs/researches/groups/group-007326-06ff03e7b4d4_research.md`

## `sources/lttng-tools/src/bin/lttng/commands/list_triggers.cpp`
Purpose: implements `lttng list-triggers` in both text and MI modes, including detailed condition/action formatting and error-query reporting.

Important symbols/configuration:
- Arg parsing via `argpar`; supported flags are only `--help` and `--list-options`.
- Condition printers: session consumed size, buffer usage, session rotation, event-rule matches.
- Event-rule printers cover user/kernel tracepoints, JUL/log4j/log4j2/python logging, kernel kprobe/uprobe/syscall.
- Action printers cover notify/start/stop/rotate/snapshot session actions plus rate policies.
- Error-query helpers: `print_error_query_results`, plus trigger/condition/action query callbacks for MI.
- Sorting: `print_sorted_triggers()` filters anonymous triggers and orders named triggers with `qsort`.

Dependencies:
- Trigger, condition, action, event-rule, error-query, and MI APIs from LTTng.
- `common/argpar-utils`, dynamic pointer array, loglevel helpers, and internal type-to-string helpers.

Integration role:
- Separate command from `list`, but conceptually parallel: it introspects daemon-managed state and can serialize it in MI.
- Uses shared MI writer conventions and command help/list-options patterns.

Risks:
- Large number of `LTTNG_ASSERT`/`abort()` branches assume API invariants; malformed or newly extended trigger/action types can terminate the CLI.
- `print_sorted_triggers()` passes `num_triggers` to `qsort` even though anonymous triggers are skipped; sorting size should logically be the filtered count, so this deserves scrutiny.
- Human output mixes `_MSG` incremental printing with `MSG` finalization; format maintenance is delicate.

Study notes:
- This command predates the newer wrapper-heavy `list` rewrite and stays close to raw C APIs.
- Error-query plumbing is a major part of the command’s value, not just cosmetic output.
