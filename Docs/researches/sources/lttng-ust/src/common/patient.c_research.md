# Research: sources/lttng-ust/src/common/patient.c

Source group: `group-007370-ce43764f8fbe`
Grouped report: `Docs/researches/groups/group-007370-ce43764f8fbe_research.md`

## `sources/lttng-ust/src/common/patient.c`
- Implements retrying write/send helpers that handle `EINTR` and partial writes.
- `ust_patient_write()` and `ust_patient_send()` loop until the entire buffer is sent or a non-retry failure occurs; `ust_patient_writev()` mutates the supplied `iovec` array to advance through partial writes.
- Dependencies are just POSIX I/O/syscalls; this is used by logging and likely other control-plane write paths.
- Risks: `ust_patient_writev()` intentionally destructively updates `iov_base`/`iov_len`, so callers must not expect the original vector to remain intact.
