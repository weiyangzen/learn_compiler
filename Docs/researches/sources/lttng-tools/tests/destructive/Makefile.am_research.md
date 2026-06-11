# Research: sources/lttng-tools/tests/destructive/Makefile.am

Source group: `group-007344-a9d8c583f88d`
Grouped report: `Docs/researches/groups/group-007344-a9d8c583f88d_research.md`

## `sources/lttng-tools/tests/destructive/Makefile.am`
- Automake definition for destructive tests; currently exposes the `metadata-regeneration` script as both `noinst_SCRIPTS` and `TESTS`.
- Uses the TAP driver via `tests/utils/tap-driver.sh` and always adds the `warn_processes.sh` post-script.
- `all-local`/`clean-local` support out-of-tree builds by copying the test script into the build dir.
- Integration role is explicit segregation of destructive coverage from normal regression suites. Risk is low-level: test membership is fully manual, so new destructive scripts must be listed in multiple variables.
