# Research: sources/lttng-tools/tests/utils/testapp/gen-py-events.py

Source group: `group-007349-ef62b5e3d1f4`
Grouped report: `Docs/researches/groups/group-007349-ef62b5e3d1f4_research.md`

## `sources/lttng-tools/tests/utils/testapp/gen-py-events.py`
Purpose: Python logging test application for LTTng UST Python-agent scenarios.

Important symbols/configuration: imports `lttngust`, creates loggers `python-ev-test1` and `python-ev-test2`, CLI options for iteration count, wait duration, firing debug/second events, and ready/go synchronization files; main loop emits `INFO` events and optional `DEBUG` events.

Dependencies/integration: depends on the `lttngust` Python package and standard `logging`. Built/packaged as a copied script by `Makefile.am`.

Risks: synchronization polling uses coarse `0.5s` sleep; any `ImportError` aborts immediately; ready/go file contract is strict and enforced with pre-existence checks.

Study notes: agent-domain tests can use this to verify logger-name matching, log-level filtering, and synchronized startup.
