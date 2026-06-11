# Research: sources/lttng-tools/src/common/consumer/monitor-timer-task.cpp

Source group: `group-007330-1eec9fcb0da0`
Grouped report: `Docs/researches/groups/group-007330-1eec9fcb0da0_research.md`

## `sources/lttng-tools/src/common/consumer/monitor-timer-task.cpp`
- Implements periodic channel buffer usage sampling and reporting to sessiond.
- Important symbols:
  - Local `sample_channel_positions()` snapshots each stream, computes per-stream `produced - consumed`, tracks channel `highest`/`lowest` usage, and sums `stream.output_written`.
  - `monitor_timer_task::_run()` selects backend callbacks based on `the_consumer_data.type`, fills `lttcomm_consumer_channel_monitor_msg`, and writes it atomically to `_channel_monitor_pipe`.
- Dependencies: kernel/UST snapshot APIs, consumer state, URCU iteration via `channel.get_streams()`, sessiond communication struct `lttcomm_consumer_channel_monitor_msg`.
- Integration role:
  - Periodic observability path for sessiond to track buffer pressure and consumed volume.
  - Uses `output_written` rather than consumed snapshot for total-consumed accounting.
- Risks:
  - Pipe write assumes `sizeof(msg) <= PIPE_BUF`; safe today, but future message growth would matter.
  - Sampling holds channel then stream locks and can skip deleted nodes; stats can be approximate under churn.
  - Dropped samples on `EAGAIN` are silent operationally except for debug logging.
- Study notes:
  - “Highest/lowest use” is instantaneous buffer occupancy; “consumed_since_last_sample” is derived from cumulative output bytes.
  - Backend selection mirrors the consumer’s kernel/UST split pattern.
