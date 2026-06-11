# Research: sources/lttng-tools/include/lttng/tracker.h

Source group: `group-007312-6699c63e4480`
Grouped report: `Docs/researches/groups/group-007312-6699c63e4480_research.md`

## `sources/lttng-tools/include/lttng/tracker.h`
Public API for process-attribute trackers used to filter kernel and userspace events by PID/UID/GID and names. Key pieces are process-attribute/tracking-policy/value-type enums, tracker handle and values set APIs, many typed add/remove helpers, and deprecated PID-only compatibility calls. Integration role is per-session, per-domain filtering policy management via the session daemon. Risks are API breadth and subtle domain differences between real and virtual IDs; study it as a policy API rather than a simple PID list.
