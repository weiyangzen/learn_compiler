# Research: sources/lttng-tools/src/bin/lttng-sessiond/ust-event-notifier-notification.hpp

Source group: `group-007324-5c439e7a1508`
Grouped report: `Docs/researches/groups/group-007324-5c439e7a1508_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-event-notifier-notification.hpp`
- Purpose: declares the notification header DTO and the helper API used by the notification thread.
- Important symbols: `event_notifier_notification_header { uint64_t token; std::size_t capture_buf_size; }`; `read_event_notifier_notification_header()` is compiled only when `HAVE_LIBLTTNG_UST_CTL` is enabled.
- Dependencies/integration: uses `vendor/optional.hpp`; the `#ifdef` boundary isolates UST-control-dependent code from unsupported builds.
- Risks/study notes: the no-UST fallback aborts unconditionally, so any call path reaching it is a logic/configuration bug rather than a recoverable runtime condition.
