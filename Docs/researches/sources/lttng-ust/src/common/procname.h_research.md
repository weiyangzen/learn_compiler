# Research: sources/lttng-ust/src/common/procname.h

Source group: `group-007370-ce43764f8fbe`
Grouped report: `Docs/researches/groups/group-007370-ce43764f8fbe_research.md`

## `sources/lttng-ust/src/common/procname.h`
- Inline helper to append `-ust` to the current thread/process name using pthread name APIs.
- `lttng_ust_setustprocname()` reads the current name, truncates if needed to keep within `LTTNG_UST_ABI_PROCNAME_LEN`, appends `LTTNG_UST_PROCNAME_SUFFIX`, then sets the new name.
- Depends on `compat/pthread.h` wrappers and `lttng/ust-abi.h` name-length constants.
- Risks: uses `sprintf()` into a fixed buffer but bounds are precomputed; failure paths return underlying pthread/sprintf errors.
