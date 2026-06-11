# Research: sources/pkg-config/glib/glib.mk

Source group: `group-007609-a7c62006f075`
Grouped report: `Docs/researches/groups/group-007609-a7c62006f075_research.md`

## `sources/pkg-config/glib/glib.mk`
Purpose: shared make fragment for GLib testing/coverage/install-test conventions; important symbols are `GTESTER`, `GTESTER_REPORT`, `TEST_PROGS` assembly, recursive `test`/`test-report`/`perf-report` targets, lcov helpers, and installed/uninstalled test variable conventions. Dependencies: Automake variables, GLib test binaries, and environment variables like `GTESTER_LOGDIR`; integration role is standardizing how GLib subdirs declare and run tests. Risks/study notes: this file encodes nontrivial policy around what gets built, run, distributed, and installed as tests.
