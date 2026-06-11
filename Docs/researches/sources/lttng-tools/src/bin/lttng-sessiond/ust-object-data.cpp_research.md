# Research: sources/lttng-tools/src/bin/lttng-sessiond/ust-object-data.cpp

Source group: `group-007324-5c439e7a1508`
Grouped report: `Docs/researches/groups/group-007324-5c439e7a1508_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-object-data.cpp`
- Purpose: implements move-only RAII ownership for `lttng_ust_abi_object_data`.
- Important symbols: constructor takes raw ownership, `duplicate()` calls `lttng_ust_ctl_duplicate_ust_object_data()`, `release()` transfers raw ownership, `_cleanup()` releases via `lttng_ust_ctl_release_object(-1, _obj)` then `free()`.
- Dependencies/integration: used by stream groups, map groups, and likely other UST object lifetimes; treats `-EPIPE` and `-LTTNG_UST_ERR_EXITING` as tolerated cleanup races.
- Risks/study notes: cleanup always uses socket fd `-1`, reflecting objects that may outlive originating apps; duplication failure throws POSIX-style exceptions, so callers must be exception-safe around transport-object fanout.
