# Research: sources/lttng-tools/tests/unit/test_relayd_backward_compat_group_by_session.cpp

Source group: `group-007348-a0f9ad5e5862`
Grouped report: `Docs/researches/groups/group-007348-a0f9ad5e5862_research.md`

## `sources/lttng-tools/tests/unit/test_relayd_backward_compat_group_by_session.cpp`
- Purpose: table-driven validation of relayd path rewriting for `--group-by-session` backward-compatibility logic.
- Important symbols: `struct test`, `craft_expected()`, `backward_compat_group_by_session()`, `NUM_TESTS_PER_TEST 1`.
- Dependencies: local `"backward-compatibility-group-by.hpp"` plus `time_to_datetime_str()` from `common/time.hpp`.
- Integration role: preserves how legacy stream paths are normalized into session-grouped output paths across default, named, live, snapshot, extra-path, and malformed inputs.
- Risks/study notes: expectations are partly time-dependent via current `time(nullptr)` when the path lacks an embedded creation timestamp. Invalid cases only assert null return, not error classification.
