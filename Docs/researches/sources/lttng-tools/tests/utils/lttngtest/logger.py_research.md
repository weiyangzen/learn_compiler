# Research: sources/lttng-tools/tests/utils/lttngtest/logger.py

Source group: `group-007349-ef62b5e3d1f4`
Grouped report: `Docs/researches/groups/group-007349-ef62b5e3d1f4_research.md`

## `sources/lttng-tools/tests/utils/lttngtest/logger.py`
Purpose: minimal injectable logging mixin for the test utilities.

Important symbols/configuration: `_Logger` stores an optional callable, `_log()` forwards messages if present, and `logger` exposes the callable.

Dependencies/integration: imported by `environment.py` and `lttng.py` to give threaded process consumers and controllers a shared logging interface.

Risks: intentionally tiny; no formatting, synchronization, or failure isolation around the callback.

Study notes: this is a pure adapter layer, so most behavior comes from callers deciding when to emit logs.
