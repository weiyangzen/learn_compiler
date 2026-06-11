# Research: sources/lttng-tools/tests/regression/tools/notification/rotation.c

Source group: `group-007345-19a363b1ac0a`
Grouped report: `Docs/researches/groups/group-007345-19a363b1ac0a_research.md`

## `sources/lttng-tools/tests/regression/tools/notification/rotation.c`
- Purpose: tests notification delivery for session rotation ongoing/completed conditions and their evaluations.
- Important symbols: `setup_rotation_trigger()`, `test_notification()`, `test_rotation_ongoing_notification()`, `test_rotation_completed_notification()`, and `struct session`.
- Dependencies: rotation-related condition/evaluation APIs, notification channel, and `lttng_rotate_session()`.
- Integration role: validates that rotation triggers can be registered/subscribed and that completed notifications carry a local archive location matching the session output path.
- Risks: `expected_rotation_id` is declared but unused; polling uses `sleep(1)` while waiting for completion; assumes local archive location type.
- Study note: this file checks both condition metadata and evaluation payload, not just notification presence.
