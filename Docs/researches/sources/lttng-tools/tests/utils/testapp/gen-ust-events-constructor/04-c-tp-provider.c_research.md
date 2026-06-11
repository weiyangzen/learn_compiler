# Research: sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/04-c-tp-provider.c

Source group: `group-007349-ef62b5e3d1f4`
Grouped report: `Docs/researches/groups/group-007349-ef62b5e3d1f4_research.md`

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/04-c-tp-provider.c`
Purpose: C TU that uses `TRACEPOINT_CREATE_PROBES` instead of `TRACEPOINT_DEFINE`, testing provider/probe creation timing relative to constructors and destructors.

Important symbols/configuration: helper-call constructors/destructors before provider creation, `#define TRACEPOINT_CREATE_PROBES` before including `tp.h`, and direct tracepoint calls after provider creation.

Dependencies/integration: another permutation in the constructor/destructor tracepoint-initialization test matrix.

Risks: probe creation timing is subtle; this file is specifically checking whether constructors/destructors can safely hit tracepoints around provider probe generation.

Study notes: unlike the `TRACEPOINT_DEFINE` cases, this one targets probe instantiation semantics directly.
