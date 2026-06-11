# Research: sources/lttng-tools/tests/utils/utils.sh

Source group: `group-007350-ea71e13e869b`
Grouped report: `Docs/researches/groups/group-007350-ea71e13e869b_research.md`

## `sources/lttng-tools/tests/utils/utils.sh`
**Purpose:** large shell helper library that drives the LTTng test suite: daemon lifecycle, session/channel/event management, trace validation, sync waiting, path validation, and miscellaneous environment setup. **Key symbols/config:** `LTTNG_*_PATH` resolution, default timeouts, `cleanup`/`full_cleanup`, `lttng_pgrep`, many `start_*`, `stop_*`, `enable_*`, `validate_trace*`, and trace-path assertion helpers. **Deps/integration:** sourced by test scripts, depends on built binaries, TAP helpers, `babeltrace2`, system tools, and environment variables like `LTTNG_TEST_LOG_DIR`. **Risks/study:** this is operational glue, not just helpers; when analyzing tests, treat it as the control plane for spawning daemons, asserting traces, and managing race-prone sync behavior.
