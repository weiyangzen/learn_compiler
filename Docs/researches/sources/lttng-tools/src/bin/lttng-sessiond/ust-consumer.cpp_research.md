# Research: sources/lttng-tools/src/bin/lttng-sessiond/ust-consumer.cpp

Source group: `group-007323-dfbabbccc6fc`
Grouped report: `Docs/researches/groups/group-007323-dfbabbccc6fc_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-consumer.cpp`
Purpose: sessiond-to-consumer bridge for UST channels, streams, and metadata. It serializes channel creation requests, retrieves created objects/streams from consumers, passes them to applications, destroys channels, and services consumer metadata pull requests.

Important symbols/configuration: `ask_channel_creation()` builds `lttcomm_consumer_msg` from `recording_channel_configuration`, including overwrite mode, timers, preallocation, tracefile sizing, blocking policy, trace paths, and automatic memory reclamation settings; `ust_consumer_ask_channel()` extracts the trace-class channel ID before taking the consumer socket lock to preserve lock ordering; `ust_consumer_get_channel()` receives one channel object plus N streams and pre-reserves `ua_chan->streams` to avoid throwing while the socket lock is held; `ust_consumer_send_channel_to_ust()` injects the app owner ID into the UST channel object; `ust_consumer_metadata_request()` resolves a trace class from the global index and delegates to `ust_app_push_metadata()`.

Dependencies/integration: depends on consumer daemon protocol helpers, `app_session`/`app_channel`/`app_stream`, `ust-trace-class-index`, trace chunk APIs, and the common consumer socket model. It is the transport layer that the UST domain orchestrator uses to realize actual consumer-side buffers.

Risks: lock ordering is explicitly delicate. The code avoids taking app-command-socket locks from destructors while holding consumer socket locks, and it avoids trace-class lock acquisition under consumer lock. Path creation and metadata ordering are also significant: metadata channels must be created after data channels for consumer/relayd expectations.

Study notes: read this together with orchestrator `_create_channel_per_uid/_per_pid()` and `ust_app_push_metadata()`. The key mental model is three-stage setup: ask consumer to create buffers, fetch channel/streams back from consumer, then forward them to the app tracer.
