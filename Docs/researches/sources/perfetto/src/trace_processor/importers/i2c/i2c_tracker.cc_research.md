# Research: sources/perfetto/src/trace_processor/importers/i2c/i2c_tracker.cc

Source group: `group-007510-471c5882fad0`
Grouped report: `Docs/researches/groups/group-007510-471c5882fad0_research.md`

## `sources/perfetto/src/trace_processor/importers/i2c/i2c_tracker.cc`
- Purpose: tracks in-flight I2C transactions per thread/adapter and emits begin/end slices.
- Important symbols: constructor pre-interning adapter names `i2c-%zu`, `Enter`, `Exit`, `inflight_i2c_ops_`.
- Dependencies: `TrackTracker`, `SliceTracker`, `TraceStorage`, base string formatting.
- Integration role: lightweight state machine shared by importers that see `i2c_read`/`i2c_write`/`i2c_result` style events.
- Risks: no bounds check on `adapter_nr` before indexing fixed `i2c_adapter_to_string_id_`; invalid large adapter ids would index out of range. Matching logic only checks the most recent stack entry per thread, so unexpected nesting/order is silently ignored.
- Study notes: `msg_nr` is stored as `msg_nr + 1`, while exit matches against `nr_msgs`, reflecting zero-based message numbering on entry vs count on exit.
