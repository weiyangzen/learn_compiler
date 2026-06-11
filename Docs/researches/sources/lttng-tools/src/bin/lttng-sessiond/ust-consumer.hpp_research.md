# Research: sources/lttng-tools/src/bin/lttng-sessiond/ust-consumer.hpp

Source group: `group-007323-dfbabbccc6fc`
Grouped report: `Docs/researches/groups/group-007323-dfbabbccc6fc_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-consumer.hpp`
Purpose: declarations for the UST consumer bridge APIs.

Important symbols/configuration: exposes `ust_consumer_ask_channel`, `ust_consumer_get_channel`, `ust_consumer_destroy_channel`, `ust_consumer_send_stream_to_ust`, `ust_consumer_send_channel_to_ust`, and conditionally `ust_consumer_metadata_request()`.

Dependencies/integration: includes `ust-app.hpp` and trace chunk support; consumers are invoked from orchestrator/app-session code rather than directly from generic session logic.

Risks: stubbed `-ENOSYS` behavior under `!HAVE_LIBLTTNG_UST_CTL` means callers must already be in a configuration where UST support is gated correctly.

Study notes: header is thin; most real behavior is in `.cpp`. It primarily marks the seam between orchestration logic and the consumer transport layer.
