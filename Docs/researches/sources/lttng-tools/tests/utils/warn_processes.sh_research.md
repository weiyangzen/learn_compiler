# Research: sources/lttng-tools/tests/utils/warn_processes.sh

Source group: `group-007350-ea71e13e869b`
Grouped report: `Docs/researches/groups/group-007350-ea71e13e869b_research.md`

## `sources/lttng-tools/tests/utils/warn_processes.sh`
**Purpose:** preflight script that aborts test runs if potentially conflicting LTTng or `gen-ust-*` processes are already running. **Key symbols/config:** `PGREP`, opt-out env var `LTTNG_TOOLS_TESTS_DISABLE_WARN_LTTNG_PROCESSES`, colored error output, and suggested `kill -9` command. **Deps/integration:** intended to be run before the suite to reduce flakiness from leftover processes. **Risks/study:** uses some unquoted shell variables (`[ -z $PGREP ]`, `x$VAR`) in old-school style; functionally simple but intentionally conservative.
