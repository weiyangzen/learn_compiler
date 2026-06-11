# Research: sources/lttng-tools/tests/utils/lttngtest/tap_generator.py

Source group: `group-007349-ef62b5e3d1f4`
Grouped report: `Docs/researches/groups/group-007349-ef62b5e3d1f4_research.md`

## `sources/lttng-tools/tests/utils/lttngtest/tap_generator.py`
Purpose: pure-Python TAP emitter for tests, with timed cases, skip/bailout handling, and context-manager helpers.

Important symbols/configuration: `_get_time_ns()` uses `time.monotonic`; `MissingPlatformRequirementAction` governs skip vs bailout policy; `TestCase` wraps per-case result state; `TapGenerator` prints the plan lazily, tracks failures, emits YAML timing blocks when `LTTNG_TESTS_TAP_AUTOTIME` is not `0`, preserves test environments on failure by setting `LTTNG_TEST_PRESERVE_TEST_ENV`, and offers `case()`/`case_raises()` context managers.

Dependencies/integration: standalone except for `os`, `sys`, and environment variables. Meant to match the TAP conventions consumed by `tap-driver.sh`.

Risks: destructor-based bailout on missing tests (`__del__`) can fire during abnormal interpreter shutdown; `skip_all()` uses `_print`, which itself emits a normal plan first, so the resulting output path for `1..0` relies on the current control flow and is subtle.

Study notes: the missing-platform behavior mirrors shell TAP helpers, so cross-language tests share policy knobs.
