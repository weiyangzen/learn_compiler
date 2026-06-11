# Research: sources/lttng-tools/src/common/consumer/metadata-switch-timer-task.hpp

Source group: `group-007330-1eec9fcb0da0`
Grouped report: `Docs/researches/groups/group-007330-1eec9fcb0da0_research.md`

## `sources/lttng-tools/src/common/consumer/metadata-switch-timer-task.hpp`
- Declares `metadata_switch_timer_task`, a periodic task bound to one metadata channel plus sessiond metadata/error sockets.
- Important symbols/configuration:
  - Constructor stores references to `_channel`, `_sessiond_metadata_socket`, `_consumer_error_socket`.
  - Doc comment explicitly warns against taking mutexes that are also held in `consumer_timer_switch_stop()`.
- Dependencies: `consumer.hpp`, scheduler.
- Integration role:
  - Scheduling wrapper used by channel metadata flush/request machinery.
- Risks:
  - Lifetime of referenced sockets/channel must exceed task lifetime.
  - Deadlock warning in the header is a key maintenance constraint.
- Study notes:
  - The header comment is more important than the code volume; it captures a non-obvious stop-path constraint.
