# Research: sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/02-c-define-tp.c

Source group: `group-007349-ef62b5e3d1f4`
Grouped report: `Docs/researches/groups/group-007349-ef62b5e3d1f4_research.md`

## `sources/lttng-tools/tests/utils/testapp/gen-ust-events-constructor/02-c-define-tp.c`
Purpose: C TU that both defines the tracepoint provider (`TRACEPOINT_DEFINE`) and emits tracepoints before and after the definition point via constructors/destructors.

Important symbols/configuration: pre-definition constructor/destructor call helper functions; `#define TRACEPOINT_DEFINE` before including `tp.h`; post-definition constructor/destructor call tracepoints directly.

Dependencies/integration: central provider-definition TU for the constructor/destructor test matrix.

Risks: intended to probe whether tracepoints are callable both before and after provider-definition code within one TU.

Study notes: this file exercises “same unit before define” and “same unit after define” cases for C.
