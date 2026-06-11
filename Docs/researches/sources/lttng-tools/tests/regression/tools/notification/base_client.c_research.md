# Research: sources/lttng-tools/tests/regression/tools/notification/base_client.c

Source group: `group-007345-19a363b1ac0a`
Grouped report: `Docs/researches/groups/group-007345-19a363b1ac0a_research.md`

## `sources/lttng-tools/tests/regression/tools/notification/base_client.c`
- Purpose: notification API test client focused on buffer-usage triggers and delivery semantics.
- Important symbols: global parsed state (`session_name`, `channel_name`, thresholds, `use_action_list`, `buffer_usage_type`, `domain_type`), `parse_arguments()`, main loop over `lttng_notification_channel_get_next_notification()`, and `handle_condition()`.
- Dependencies: public trigger/condition/action/notification APIs in `liblttng-ctl`.
- Integration role: external process used by notification regression scripts to subscribe, print sync/status lines, and validate received notifications.
- Risks: parsing uses positional arguments only; output strings are part of synchronization ABI; trigger cleanup/unsubscribe runs even after partial setup and assumes APIs tolerate nulls.
- Study note: supports both direct `notify` action and a `notify` inside an action list.
