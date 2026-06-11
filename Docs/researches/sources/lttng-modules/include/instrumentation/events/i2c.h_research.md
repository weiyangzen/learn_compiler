# Research: sources/lttng-modules/include/instrumentation/events/i2c.h

Source group: `group-007296-d691c34559c4`
Grouped report: `Docs/researches/groups/group-007296-d691c34559c4_research.md`

## `sources/lttng-modules/include/instrumentation/events/i2c.h`
- Purpose: Captures I2C transfer request/reply/result activity, including optional payload bytes.
- Important symbols/configuration: `i2c_write` and `i2c_reply` use `LTTNG_TRACEPOINT_EVENT_CODE` with a local `extract_sensitive_payload` flag and `ctf_sequence_hex` payload emission; `i2c_read` and `i2c_result` are metadata-only.
- Dependencies/integration: Depends on `struct i2c_adapter` and `struct i2c_msg`; integrates with a global runtime knob `extract_sensitive_payload`, read via `LTTNG_READ_ONCE`.
- Risks/study notes: The major concern is data exposure and trace size inflation when payload capture is enabled; study the runtime control path for `extract_sensitive_payload` if traces unexpectedly contain or omit buffers.
