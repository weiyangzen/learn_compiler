# Research: sources/lttng-tools/src/bin/lttng/commands/disable_events.cpp

Source group: `group-007325-e085861762a3`
Grouped report: `Docs/researches/groups/group-007325-e085861762a3_research.md`

## `sources/lttng-tools/src/bin/lttng/commands/disable_events.cpp`
- Purpose: implements `lttng disable-event`, supporting domain selection and instrumentation-type filtering for kernel, UST, and agent domains.
- Important symbols/configuration: globals for domain flags, `opt_disable_all`, `opt_event_type`, and `opt_channel_name`; helpers `print_event_type()`, `mi_print_event()`, and `disable_events()`.
- Dependencies: `lttng_disable_event_ext`, `lttng_create_handle`, domain type strings, default channel naming, and MI output helpers.
- Integration role: converts CLI options to an `lttng_event` template, then disables either all events of a type or a comma-split list of named events in a channel/session/domain tuple.
- Risks: the “disable all” error path logs `lttng_strerror(command_ret)` before `command_ret` is assigned from `disable_ret`, so the reported error can be wrong; instrumentation-type validation is partial and domain-specific; many globals again imply non-reentrancy.
- Study notes: this is still on the older event API (`lttng_event` + `lttng_disable_event_ext`), unlike `add_trigger.cpp` which uses richer event-rule objects.
