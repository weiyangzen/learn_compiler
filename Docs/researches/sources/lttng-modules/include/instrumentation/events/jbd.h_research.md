# Research: sources/lttng-modules/include/instrumentation/events/jbd.h

Source group: `group-007296-d691c34559c4`
Grouped report: `Docs/researches/groups/group-007296-d691c34559c4_research.md`

## `sources/lttng-modules/include/instrumentation/events/jbd.h`
- Purpose: Traces classic JBD journal checkpointing, commit stages, transaction dropping, tail cleanup, and superblock writes.
- Important symbols/configuration: Event class `jbd_commit` fans out to start/locking/flushing/logging stages; `journal_write_superblock` is exposed as `jbd_journal_write_superblock`.
- Dependencies/integration: Built on `linux/jbd.h` types `journal_t`, `transaction_t`, and `tid_t`; directly reads journal device and transaction IDs from JBD internals.
- Risks/study notes: Simpler than `jbd2.h` because it lacks the newer type/version matrix; mainly relevant for older journal users and for comparing pre-jbd2 ABI shape.
