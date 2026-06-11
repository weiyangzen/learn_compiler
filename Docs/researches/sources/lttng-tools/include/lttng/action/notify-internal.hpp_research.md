# Research: sources/lttng-tools/include/lttng/action/notify-internal.hpp

Source group: `group-007310-efafde595b0d`
Grouped report: `Docs/researches/groups/group-007310-efafde595b0d_research.md`

## `sources/lttng-tools/include/lttng/action/notify-internal.hpp`
Internal layout for the “notify” action: parent `lttng_action` plus a `lttng_rate_policy *policy`, and a payload constructor. It is the minimal action subtype, likely used when only notification delivery is needed. Risk is ordinary ownership/lifetime management of the copied policy.
