# Research: sources/lttng-tools/src/bin/lttng/commands/enable_rotation.cpp

Source group: `group-007325-e085861762a3`
Grouped report: `Docs/researches/groups/group-007325-e085861762a3_research.md`

## `sources/lttng-tools/src/bin/lttng/commands/enable_rotation.cpp`
- Purpose: implements enabling periodic and size-threshold automatic rotation schedules on a session.
- Important symbols/configuration: `OPT_TIMER`, `OPT_SIZE`; `schedule_type_str[]`; `add_schedule()` validates and installs one schedule object per requested type.
- Dependencies: `utils_parse_time_suffix`, `utils_parse_size_suffix`, rotation schedule constructors/setters, `lttng_session_add_rotation_schedule`, MI rotation serialization, default-session lookup.
- Integration role: direct CLI wrapper for adding schedules, with support for enabling both timer- and size-based rotation in one command and emitting structured results.
- Risks: `schedule_type_str[]` order differs from the disable-side file and depends on enum indexing being stable; parsing accepts only one value per schedule type per invocation; error flow is still mostly C-style and global-state driven.
- Study notes: together with `disable_rotation.cpp`, this shows the full lifecycle of session rotation schedule management through liblttng.
