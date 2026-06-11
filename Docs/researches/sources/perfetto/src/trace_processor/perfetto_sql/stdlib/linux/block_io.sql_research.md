# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/block_io.sql

Source group: `group-007526-1838b29d2e43`
Grouped report: `Docs/researches/groups/group-007526-1838b29d2e43_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/block_io.sql`
Purpose: Linux block I/O queue-depth and device-ID helpers.

Important symbols/configuration: `linux_active_block_io_operations_by_device` joins `slice` to `track.type = 'block_io'`, extracts `block_device`, and uses `intervals_overlap_count_by_group!` to compute concurrent ops; `linux_device_major_id` and `linux_device_minor_id` decode Linux `dev_t`.

Dependencies: `intervals.overlap`, `slice`, `track`, `extract_arg`.

Integration role: translates block I/O slices into queue-depth time series and utility decoding functions.

Risks/study notes: assumes track dimension args carry `block_device`; device ID bit arithmetic is specific to the encoded userland `dev_t` layout.
