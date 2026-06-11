# Research: sources/lttng-ust/tests/utils/Makefile.am

Source group: `group-007376-c307a187d43b`
Grouped report: `Docs/researches/groups/group-007376-c307a187d43b_research.md`

## `sources/lttng-ust/tests/utils/Makefile.am`
Purpose: build/distribution rules for the TAP support library and helper scripts. Important configuration: static library `libtap.a`, scripts `tap-driver.sh`, `tap.sh`, `utils.sh`. Integration role: common test harness infrastructure consumed by many unit tests; study note: this is the visible anchor for TAP-based assertions across the suite.
