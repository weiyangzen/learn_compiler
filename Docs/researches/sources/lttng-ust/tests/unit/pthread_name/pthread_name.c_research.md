# Research: sources/lttng-ust/tests/unit/pthread_name/pthread_name.c

Source group: `group-007376-c307a187d43b`
Grouped report: `Docs/researches/groups/group-007376-c307a187d43b_research.md`

## `sources/lttng-ust/tests/unit/pthread_name/pthread_name.c`
Purpose: TAP test for `lttng_pthread_{get,set}name_np` wrappers and `lttng_ust_setustprocname()`. Important symbols: name-length boundary cases, expected `-ust` suffix truncation, `ERANGE` handling; deps: `common/compat/pthread.h`, `common/procname.h`, TAP. Integration role: documents exact 16-byte name handling and suffixing behavior; study note: this is a behavioral spec for thread-name mutation.
