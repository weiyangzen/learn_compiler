# Research: sources/lttng-tools/src/lib/lttng-ctl/channel.cpp

Source group: `group-007339-b91b83964f3e`
Grouped report: `Docs/researches/groups/group-007339-b91b83964f3e_research.md`

## `sources/lttng-tools/src/lib/lttng-ctl/channel.cpp`
- Purpose: client-side notification channel transport for sessiond; opens the Unix socket, performs protocol handshake, sends subscribe/unsubscribe commands, and delivers notifications or “dropped” markers.
- Key symbols: `receive_message()` fills `reception_payload` with header/payload/fds; `create_notification_from_current_message()` deserializes `lttng_notification`; `lttng_notification_channel_get_next_notification()` blocks on poll then returns one notification; `lttng_notification_channel_has_pending_notification()` is a non-blocking prefetch/queueing path; `receive_command_reply()` interleaves command replies with async notifications; `send_condition_command()` serializes conditions and passes attached fds.
- Dependencies/integration: tightly coupled to `lttcomm_*` Unix-socket helpers, `lttng_payload`, notification/condition serializers, `DEFAULT_*` protocol limits, and internal `lttng_notification_channel_message*` wire structs.
- Risks/study notes: comments explicitly note a protocol hazard: once `receive_message()` starts a short/incomplete frame can block indefinitely despite signal handling; queue coalesces dropped notifications by storing `notification == nullptr`; version compatibility is enforced only on major version during handshake.
