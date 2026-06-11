# Research: sources/lttng-ust/m4/ae_pthread_setname_np.m4

Source group: `group-007369-e6d70537fddf`
Grouped report: `Docs/researches/groups/group-007369-e6d70537fddf_research.md`

## `sources/lttng-ust/m4/ae_pthread_setname_np.m4`
Purpose: companion probe for `pthread_setname_np` variants. It also depends on `AX_PTHREAD`, tests Linux/Solaris/FreeBSD/Mac spellings, and emits `HAVE_PTHREAD_SETNAME_NP_WITH_TID`, `...WITHOUT_TID`, or `HAVE_PTHREAD_SET_NAME_NP_WITH_TID`. Integration role is direct support for `lttng_pthread_setname_np()` in the compat header. Risk: like the get-name macro, it only proves linkability; caller-side normalization of error behavior is still necessary.
