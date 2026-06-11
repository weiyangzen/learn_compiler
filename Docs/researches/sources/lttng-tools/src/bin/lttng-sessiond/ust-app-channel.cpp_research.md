# Research: sources/lttng-tools/src/bin/lttng-sessiond/ust-app-channel.cpp

Source group: `group-007322-45801937d585`
Grouped report: `Docs/researches/groups/group-007322-45801937d585_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-app-channel.cpp`
Implements UST per-app channel lifecycle: key allocation, destructor-driven release, enable/disable, context creation, per-PID/per-UID send-to-app logic, allocation-policy conversion helpers, and consumer-side channel creation handshake. Important symbols are `app_channel`, `app_stream`, `get_next_channel_key()`, `send_to_app_per_pid/per_uid()`, `do_consumer_create_channel()`, and the UST ABI channel-type conversion helpers; dependencies include the app command socket, consumer IPC, FD budget accounting, health updates, and UST object duplication APIs. Integration role: core bridge between session configuration, consumer-created stream buffers, and application-side UST tracer objects. Risks/study notes: ownership transfer is subtle (`discard_locally()` vs destructor release); per-UID mode duplicates master objects per app; `expected_stream_count` drives FD reservation, so mismatches would break accounting.
