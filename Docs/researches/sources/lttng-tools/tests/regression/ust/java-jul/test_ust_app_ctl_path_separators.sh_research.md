# Research: sources/lttng-tools/tests/regression/ust/java-jul/test_ust_app_ctl_path_separators.sh

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/ust/java-jul/test_ust_app_ctl_path_separators.sh`
- Purpose: shell regression test for colon-separated `LTTNG_UST_APP_PATH` and `LTTNG_UST_CTL_PATH` handling with the Java JUL agent and session daemon.
- Important symbols: uses helper functions from `utils.sh`, creates two temporary ctl dirs, starts `sessiond` with `LTTNG_SESSIOND_ENV_VARS`, runs the Java app with matching `LTTNG_UST_APP_PATH`, then validates 100 `lttng_jul:event` events.
- Dependencies/integration: depends on the shell helper framework, sessiond startup wrappers, Java runtime/classpath, and agent library resolution via `java.library.path`.
- Risks/study notes: path-separator handling is the core scenario; the test is Linux/Unix-specific and tightly coupled to the shell harness.
