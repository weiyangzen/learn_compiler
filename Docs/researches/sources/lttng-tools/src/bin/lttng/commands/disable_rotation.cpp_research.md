# Research: sources/lttng-tools/src/bin/lttng/commands/disable_rotation.cpp

Source group: `group-007325-e085861762a3`
Grouped report: `Docs/researches/groups/group-007325-e085861762a3_research.md`

## `sources/lttng-tools/src/bin/lttng/commands/disable_rotation.cpp`
- Purpose: implements disabling periodic and/or size-based session rotation schedules.
- Important symbols/configuration: flags `OPT_TIMER` and `OPT_SIZE`; `schedule_type_str[]`; `get_schedule()`, `create_empty_schedule()`, and `remove_schedule()`.
- Dependencies: rotation schedule query/removal APIs (`lttng_session_list_rotation_schedules`, `lttng_session_remove_rotation_schedule`), MI rotation schedule result serialization, default-session lookup.
- Integration role: lists current schedules, selects the requested type, removes it, and emits either human or MI feedback. It supports disabling multiple schedule types in one invocation.
- Risks: `schedule_type_str[]` relies on enum values matching array indices; error-path MI output uses a fabricated empty schedule object to preserve schema, which is subtle but easy to break if schedule types expand; command uses shared global writer/session name state.
- Study notes: good example of command behavior that must preserve structured MI output even on semantic failure.
