# Research: sources/lttng-tools/src/bin/lttng-sessiond/ust-app-ctx.hpp

Source group: `group-007322-45801937d585`
Grouped report: `Docs/researches/groups/group-007322-45801937d585_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/ust-app-ctx.hpp`
Declares `app_context` with handle/object pointer/config reference plus the `is_context_redundant()` API under UST support. Integration role: minimal per-app context state shared by channel orchestration. Study note: copy/move are disabled, reinforcing one-owner lifetime tied to `app_channel`.
