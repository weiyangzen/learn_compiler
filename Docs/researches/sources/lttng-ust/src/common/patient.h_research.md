# Research: sources/lttng-ust/src/common/patient.h

Source group: `group-007370-ce43764f8fbe`
Grouped report: `Docs/researches/groups/group-007370-ce43764f8fbe_research.md`

## `sources/lttng-ust/src/common/patient.h`
- Hidden declarations for the retrying I/O helpers.
- Exposes `ust_patient_write`, `ust_patient_writev`, and `ust_patient_send`.
- Integration is low-level utility plumbing for signal-safe or robust output paths.
- Study note: this header uses `ssize_t`/`iovec` types directly, so include order matters in consumers.
