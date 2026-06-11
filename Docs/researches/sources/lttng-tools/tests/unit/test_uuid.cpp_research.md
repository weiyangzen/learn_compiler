# Research: sources/lttng-tools/tests/unit/test_uuid.cpp

Source group: `group-007348-a0f9ad5e5862`
Grouped report: `Docs/researches/groups/group-007348-a0f9ad5e5862_research.md`

## `sources/lttng-tools/tests/unit/test_uuid.cpp`
- Purpose: tests UUID parse/format/equality/copy/generation helpers.
- Important symbols: `lttng_uuid_from_str()`, `lttng_uuid_to_str()`, `lttng_uuid_generate()`, equality operators on `lttng_uuid`, `LTTNG_UUID_VER`.
- Dependencies: `common/uuid.hpp`, C assertions/TAP.
- Integration role: regression net for UUID textual ABI and version/variant bit generation rules.
- Risks/study notes: generation test checks UUID variant/version bits explicitly, which is the strongest contract here. Parsing tests cover mixed-case strings and many malformed patterns.
