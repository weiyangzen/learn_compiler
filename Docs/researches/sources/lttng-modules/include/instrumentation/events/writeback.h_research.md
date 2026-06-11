# Research: sources/lttng-modules/include/instrumentation/events/writeback.h

Source group: `group-007297-2c226a9bd1d3`
Grouped report: `Docs/researches/groups/group-007297-2c226a9bd1d3_research.md`

## `sources/lttng-modules/include/instrumentation/events/writeback.h`
- Purpose: large writeback/inode dirtying instrumentation layer with many kernel-version-specific field adaptations.
- Important symbols: helper `lttng_bdi_dev_name()`; macro `show_inode_state(state)`; page/folio dirtying events; dirty inode/write inode/writeback work classes; global dirty-state, dirty-rate limiting, `balance_dirty_pages`, congestion wait, and single-inode writeback events.
- Version/config logic: extensive branching for `bdi_dev_name` export availability (`5.7+`), `folio` vs `page` (`5.16+`/`5.2+`), `inode_state_read_once()` (`6.19+`), `for_reclaim` removal (`6.17+`), global page-state APIs, and evolving `balance_dirty_pages` prototypes (`6.14.2+`, `6.15+`).
- Dependencies: `linux/backing-dev.h`, `linux/writeback.h`, `inode_to_bdi`, page-state helpers, `global_dirty_limit`, `current->nr_dirtied_pause`, optional `CONFIG_CGROUP_WRITEBACK`.
- Integration role: central compatibility surface for filesystem writeback telemetry, carefully avoiding unexported symbols on older kernels.
- Risks/study notes: this file is highly sensitive to upstream MM/writeback churn; comments explicitly document ABI/export traps. `show_inode_state` is maintained partly to force compiler warnings if upstream changes the valid flags set.
