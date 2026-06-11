# Research: sources/lttng-tools/tests/utils/tap-driver.sh

Source group: `group-007349-ef62b5e3d1f4`
Grouped report: `Docs/researches/groups/group-007349-ef62b5e3d1f4_research.md`

## `sources/lttng-tools/tests/utils/tap-driver.sh`
Purpose: Automake TAP driver adapted for the LTTng test suite, responsible for running tests, capturing TAP, writing `.trs` metadata, and preserving/removing per-test LTTng log directories.

Important symbols/configuration: CLI options such as `--log-file`, `--trs-file`, `--expect-failure`, `--merge`, `--ignore-exit`, and `--comments`; `TIME_SCRIPT` points to `tests/utils/tap/clock`; environment variable `LTTNG_CURRENT_TEST` identifies the running test; optional `${log_file}.d` is created and exported as `LTTNG_TEST_LOG_DIR`; the embedded AWK parser computes result classes (`PASS`, `FAIL`, `XFAIL`, `XPASS`, `SKIP`, `ERROR`) and writes recheck/copy-in-log metadata.

Dependencies/integration: orchestrates shell test commands, AWK, `stdbuf`, `realpath`, and the compiled `clock` utility. It is the bridge between raw TAP producers and Automake’s result bookkeeping.

Risks: large embedded AWK logic is format-sensitive and hard to modify safely; the driver relies on the last pipeline line being the numeric exit status; buffering/merge behavior is delicate; cleanup of `LTTNG_TEST_LOG_DIR` only happens on zero exit status.

Study notes: LTTng-specific customization is mainly the per-test log directory export and automatic timing integration, not the TAP parser itself.
