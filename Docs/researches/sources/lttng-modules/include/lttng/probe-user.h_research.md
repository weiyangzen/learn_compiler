# Research: sources/lttng-modules/include/lttng/probe-user.h

Source group: `group-007304-952e099d24af`
Grouped report: `Docs/researches/groups/group-007304-952e099d24af_research.md`

## `sources/lttng-modules/include/lttng/probe-user.h`
Helpers for safe-ish user memory access from tracing paths. It exposes a fault-avoiding user string length routine and an inline checked copy helper.
Important symbols are `lttng_strlen_user_inatomic` and `lttng_copy_from_user_check_nofault()`, which wraps `access_ok`, disables page faults, and uses `__copy_from_user_inatomic`. Dependencies are on `wrapper/uaccess.h`. Integration role is to support trace fields sourced from user memory without sleeping; risk is that failures are collapsed to short/error paths, so callers must tolerate partial or zeroed data.
