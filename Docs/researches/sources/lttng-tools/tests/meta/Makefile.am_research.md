# Research: sources/lttng-tools/tests/meta/Makefile.am

Source group: `group-007344-a9d8c583f88d`
Grouped report: `Docs/researches/groups/group-007344-a9d8c583f88d_research.md`

## `sources/lttng-tools/tests/meta/Makefile.am`
- Defines meta-tests, currently gated to `test_shellcheck` when `HAVE_SHELLCHECK` is true.
- Uses the TAP driver with `LOG_DRIVER_FLAGS = --merge`; `EXTRA_DIST` mirrors `$(TESTS)` so enabled scripts are copied for out-of-tree builds.
- The file’s main integration role is CI hygiene rather than runtime tracing coverage.
- Risk/study note: because `TESTS` is conditional, shellcheck coverage silently disappears when the tool is absent.
