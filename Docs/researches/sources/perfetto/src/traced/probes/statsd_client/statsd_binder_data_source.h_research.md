# Research: sources/perfetto/src/traced/probes/statsd_client/statsd_binder_data_source.h

Source group: `group-007551-20b46b6eb29b`
Grouped report: `Docs/researches/groups/group-007551-20b46b6eb29b_research.md`

## `sources/perfetto/src/traced/probes/statsd_client/statsd_binder_data_source.h`
Declares the statsd binder data source. Important members are `shell_subscription_`, `subscription_id_`, `pending_flush_callback_`, `OnData`, and the weak factory used by `SubscriptionTracker`. Integration role is a producer-registered probe for Android statsd events; study note: `ClearIncrementalState` is a no-op because the probe emits standalone atom packets rather than incremental dictionaries.
