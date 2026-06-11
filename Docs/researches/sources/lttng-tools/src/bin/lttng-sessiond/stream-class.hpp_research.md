# Research: sources/lttng-tools/src/bin/lttng-sessiond/stream-class.hpp

Source group: `group-007322-45801937d585`
Grouped report: `Docs/researches/groups/group-007322-45801937d585_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/stream-class.hpp`
Declares abstract trace metadata `stream_class` with visitor support and optional type members for packet context, event header, and event context. Important symbols are `header_type`, `default_clock_class_name`, `_packet_context/_event_header/_event_context`, and protected `_accept_on_event_classes()`. Integration role: part of the trace hierarchy consumed by metadata serializers like the TSDL visitor. Risk/study note: copy/move are disabled, so ownership is intended to stay stable for pointer-based traversal.
