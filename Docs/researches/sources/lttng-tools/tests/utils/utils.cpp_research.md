# Research: sources/lttng-tools/tests/utils/utils.cpp

Source group: `group-007350-ea71e13e869b`
Grouped report: `Docs/researches/groups/group-007350-ea71e13e869b_research.md`

## `sources/lttng-tools/tests/utils/utils.cpp`
**Purpose:** shared test helpers for timing and file-based synchronization. **Key symbols:** `elapsed_time_ns`, `usleep_safe` with EINTR handling and monotonic clock accounting, `create_file`, `delete_file`, `wait_on_file` polling every 10 ms. **Deps/integration:** used broadly by UST test apps and shell scripts to coordinate state transitions. **Risks/study:** `wait_on_file` is a polling loop, so tests trade simplicity for latency/CPU wakeups; `usleep_safe` is the more careful timing primitive.
