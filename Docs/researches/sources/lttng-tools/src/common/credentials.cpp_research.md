# Research: sources/lttng-tools/src/common/credentials.cpp

Source group: `group-007330-1eec9fcb0da0`
Grouped report: `Docs/researches/groups/group-007330-1eec9fcb0da0_research.md`

## `sources/lttng-tools/src/common/credentials.cpp`
- Implements optional UID/GID accessors and equality helpers for `lttng_credentials`.
- Important symbols:
  - `lttng_credentials_get_uid/gid()`
  - `lttng_credentials_is_equal_uid/gid()`
  - `lttng_credentials_is_equal()`
- Dependencies: `credentials.hpp`, optional macros, assertions.
- Integration role:
  - Small value-utility layer used by code that needs to compare or extract partially-specified credentials.
- Risks:
  - Getter functions assume the optional fields are set and use `LTTNG_OPTIONAL_GET`; callers must respect that precondition.
- Study notes:
  - Equality helpers explicitly treat “both unset” as equal.
