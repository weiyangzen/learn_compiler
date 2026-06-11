# Research: sources/lttng-tools/tests/unit/ust-sigbus.cpp

Source group: `group-007348-a0f9ad5e5862`
Grouped report: `Docs/researches/groups/group-007348-a0f9ad5e5862_research.md`

## `sources/lttng-tools/tests/unit/ust-sigbus.cpp`
- Purpose: tiny translation unit exporting the UST SIGBUS state definition.
- Important symbols: `DEFINE_LTTNG_UST_SIGBUS_STATE()`, `LTTNG_EXPORT`.
- Dependencies: `lttng/ust-sigbus.h`, export macro header.
- Integration role: likely exists to satisfy/link the signal-bus support object during tests.
- Risks/study notes: no logic beyond one macro expansion is visible; correctness depends entirely on the macro contract.
