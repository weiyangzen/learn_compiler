# Research: sources/lttng-tools/tests/regression/tools/trigger/utils/notification-client.cpp

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/tools/trigger/utils/notification-client.cpp`
- Purpose: standalone notification consumer used by trigger tests to subscribe to notify-capable triggers and wait for either a fixed count or an end-trigger notification.
- Important symbols: command-line options include `--trigger`, `--count`, `--end-trigger`, and `--sync-after-notif-register`; `action_list_contains_notify()` inspects list actions; `is_trigger_name()` validates notification origin.
- Dependencies/integration: uses notification channel APIs, trigger listing/subscription APIs, and a `create_file()` helper from local `utils.h` for synchronization with other test processes.
- Risks/study notes: it only supports named triggers and requires matching trigger names to subscribe. Subscription logic skips triggers whose top-level action is not notify or a notify-containing list, so composite action coverage is intentionally narrow.
