# Research: sources/lttng-modules/include/wrapper/blkdev.h

Source group: `group-007304-952e099d24af`
Grouped report: `Docs/researches/groups/group-007304-952e099d24af_research.md`

## `sources/lttng-modules/include/wrapper/blkdev.h`
Block-layer compatibility wrapper. It selects the right include (`blkdev.h` vs `genhd.h`), normalizes `GENHD_FL_HIDDEN`, and optionally resolves non-exported `block_class`/`disk_type` via kallsyms when `CONFIG_KALLSYMS_ALL` is enabled.
Important symbols are `wrapper_get_block_class`, `wrapper_get_disk_type`, and `LTTNG_GENHD_FL_HIDDEN`. Main risks are runtime dependency on symbol lookup and graceful degradation to `NULL` when unavailable.
