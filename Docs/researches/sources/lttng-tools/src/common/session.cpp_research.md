# Research: sources/lttng-tools/src/common/session.cpp

Source group: `group-007335-b064c5ad3fba`
Grouped report: `Docs/researches/groups/group-007335-b064c5ad3fba_research.md`

## `sources/lttng-tools/src/common/session.cpp`
- Purpose: currently a minimal validation utility for session names.
- Important symbols: global `forbidden_name_chars` and `session_validate_name()`.
- Dependencies: `common.hpp`, `session.hpp`, libc string/allocation helpers.
- Integration role: centralizes at least one session-naming rule rather than scattering string checks through callers.
- Risks/study notes: validation is intentionally narrow here, only rejecting `/`; it duplicates the input with `strdup()` just to search for forbidden characters, which is simple but unnecessary work for a pure read-only check.
