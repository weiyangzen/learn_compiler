# Research: sources/lttng-tools/include/lttng/action/stop-session.h

Source group: `group-007310-efafde595b0d`
Grouped report: `Docs/researches/groups/group-007310-efafde595b0d_research.md`

## `sources/lttng-tools/include/lttng/action/stop-session.h`
Public API for “stop recording session” actions with the usual create/session-name/rate-policy methods. It is structurally parallel to `start-session.h` and `rotate-session.h`. Risk is the same precondition-heavy workflow: invalid until configured.
