# Research: sources/lttng-modules/include/instrumentation/events/jbd2.h

Source group: `group-007296-d691c34559c4`
Grouped report: `Docs/researches/groups/group-007296-d691c34559c4_research.md`

## `sources/lttng-modules/include/instrumentation/events/jbd2.h`
- Purpose: JBD2 trace coverage for checkpointing, commit stages, inode data submission, transaction stats, log-tail updates, and superblock writes.
- Important symbols/configuration: `jbd2_commit` class, `jbd2_run_stats`, `jbd2_checkpoint_stats`, and version-gated `jbd2_write_superblock`; newer kernels switch transaction fields to `tid_t`, and may encode `write_flags` as `blk_opf_t` with optional enum `req_op`.
- Dependencies/integration: Depends on `linux/jbd2.h` and journal statistic structs; extensively gates on upstream plus backported kernel ranges.
- Risks/study notes: Compatibility complexity centers on transaction ID typing and block-op encoding; study the conditional `CONFIG_LTTNG_EXPERIMENTAL_BITWISE_ENUM` path if consumer metadata expects symbolic request ops.
