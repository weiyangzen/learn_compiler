# Research: sources/lttng-tools/src/bin/lttng-sessiond/manage-consumer.cpp

Source group: `group-007319-791670c897c6`
Grouped report: `Docs/researches/groups/group-007319-791670c897c6_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/manage-consumer.cpp`
- Purpose: implements the consumer-management thread responsible for handshaking with a consumer daemon, wiring command/metadata sockets, forwarding initialization data, and handling asynchronous consumer error messages.
- Important symbols: readiness helpers around `sem_t`; `receive_consumer_error_msg()` reads a framed header plus bounded payload (`MAX_ERROR_MSG_PAYLOAD_SIZE`); handlers process error-code messages, owner reclaim notifications, and memory reclaim completion notifications; `thread_consumer_management()` accepts the consumer’s error-socket connection, waits for `COMMAND_SOCK_READY`, connects command/metadata sockets, sends sessiond UUID and channel monitor pipe, then polls error and metadata sockets.
- Dependencies/configuration: uses `consumer_data`, `consumer_*` helpers, `ust_consumer_metadata_request`, pending memory reclamation registry, health type `CONSUMER`, command socket wrappers, and Unix socket helpers.
- Integration role: this is the control-plane peer of each consumerd instance, bridging daemon startup and later async notifications from consumers back into sessiond.
- Risks/study notes: shutdown logic forcefully marks consumer state as `CONSUMER_ERROR`; framing and message-type validation are strict, so protocol mismatches are fatal. The thread holds `consumer_data->lock` while tearing down sockets to serialize against other command senders.
