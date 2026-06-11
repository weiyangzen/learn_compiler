# Research: sources/perfetto/src/traced/probes/ftrace/vendor_tracepoints.h

Source group: `group-007550-cc9e68ace9a1`
Grouped report: `Docs/researches/groups/group-007550-cc9e68ace9a1_research.md`

## `sources/perfetto/src/traced/probes/ftrace/vendor_tracepoints.h`
Purpose: public API for vendor tracepoint discovery, plus the Android vendor file path constant `kCategoriesFile`. It exposes separate HAL-based, file-based, and file-plus-accessibility-filtered flows.

Integration role: used when expanding vendor atrace categories into concrete ftrace events. Study note: the split APIs make it clear that file-based discovery is now a first-class path, not just a test aid.
