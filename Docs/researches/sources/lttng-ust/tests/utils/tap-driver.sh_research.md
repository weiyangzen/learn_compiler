# Research: sources/lttng-ust/tests/utils/tap-driver.sh

Source group: `group-007377-dae9a9663905`
Grouped report: `Docs/researches/groups/group-007377-dae9a9663905_research.md`

## `sources/lttng-ust/tests/utils/tap-driver.sh`
- Purpose: Automake TAP driver wrapper. Runs a test command, captures TAP output plus exit status, parses it in embedded `awk`, writes human-readable logs to `--log-file`, and writes machine-readable metadata to `--trs-file`.
- Important pieces: shell options like `--merge`, `--ignore-exit`, `--comments`, `--diagnostic-string`; embedded awk functions `setup_result_obj`, `handle_tap_plan`, `handle_tap_result`, `get_global_test_result`, `write_test_results`; result classes `PASS/FAIL/XPASS/XFAIL/SKIP/ERROR`.
- Dependencies/integration: expects `awk` via `${AM_TAP_AWK-awk}`, consumes fd 3 for log output, follows Automake `.trs` conventions such as `:global-test-result:` and `:recheck:`.
- Risks/study notes: strict `set -u` helps catch typos, but option parsing leaves mandatory vars unchecked until later; TAP parsing is deliberately defensive around late plans, duplicate plans, escaped directives, bailouts, and shell signal quirks.
