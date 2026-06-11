# Research: sources/lttng-tools/tests/regression/ust/baddr-statedump/tp.c

Source group: `group-007346-9e8d3898a269`
Grouped report: `Docs/researches/groups/group-007346-9e8d3898a269_research.md`

## `sources/lttng-tools/tests/regression/ust/baddr-statedump/tp.c`
- Purpose: probe-definition translation unit for the local provider.
- Important symbols: `TRACEPOINT_CREATE_PROBES` plus `#include "tp.h"` causes probe code emission.
- Dependencies/integration: paired with `prog.c` and `tp.h`; required for the executable to contain provider metadata.
- Risks/study notes: standard LTTng-UST provider pattern; no standalone logic.
