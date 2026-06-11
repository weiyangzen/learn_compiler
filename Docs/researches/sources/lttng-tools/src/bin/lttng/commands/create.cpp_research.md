# Research: sources/lttng-tools/src/bin/lttng/commands/create.cpp

Source group: `group-007325-e085861762a3`
Grouped report: `Docs/researches/groups/group-007325-e085861762a3_research.md`

## `sources/lttng-tools/src/bin/lttng/commands/create.cpp`
- Purpose: implements `lttng create`, including regular, snapshot, and live session creation plus optional output/shm/trace-format configuration.
- Important symbols/configuration: globals for output URLs/paths and mode flags; `enum output_type`; `create_session_descriptor()` centralizes mapping CLI options to `lttng_session_descriptor_*_create()` variants; `validate_url_option_combination()` enforces mutual exclusion among output selectors.
- Dependencies: session descriptor API (`lttng/session-descriptor.h`), URI parsing, path expansion, relayd/sessiond helpers (`check_relayd`, `spawn_relayd`, `launch_sessiond`), session listing, snapshot output listing, and config initialization.
- Integration role: translates a mixed CLI option set into the canonical session descriptor object, ensures daemons are available, calls `lttng_create_session_ext()`, then performs post-creation actions like setting shm path and emitting user/MI output.
- Risks: many global option variables mean state must be clean between invocations; output-mode matrix is complex and split between `create_session()` and `create_session_descriptor()`; `opt_no_consumer` is obsolete but still parsed; post-create shm-path failure destroys the just-created session, which is a sharp side effect.
- Study notes: this file is the main reference for how newer liblttng “session descriptor” APIs coexist with older CLI/sessiond bootstrap behavior. The reserved-name check around `DEFAULT_SESSION_NAME` is also noteworthy.
