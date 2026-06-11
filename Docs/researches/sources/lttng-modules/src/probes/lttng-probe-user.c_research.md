# Research: sources/lttng-modules/src/probes/lttng-probe-user.c

Source group: `group-007309-ade8bfdb22c1`
Grouped report: `Docs/researches/groups/group-007309-ade8bfdb22c1_research.md`

## `sources/lttng-modules/src/probes/lttng-probe-user.c`
Utility module for safe-ish user string length calculation in atomic/non-faulting contexts.

Important symbols:
`lttng_strlen_user_inatomic()` walks user memory byte-by-byte with page faults disabled, using `lttng_access_ok()` and `__copy_from_user_inatomic()`, stopping at NUL, first fault, or `LTTNG_MAX_USER_STRING_LEN` (1 MiB).

Dependencies and integration:
Exports the helper for other probe/instrumentation code that needs to size user strings without sleeping or faulting.

Risks/study notes:
The function can be expensive on long strings because it copies one byte at a time. It returns a length including the NUL terminator when present. The hard cap prevents unbounded scans.
