# Research: sources/perfetto/src/trace_redaction/verify_integrity.h

Source group: `group-007544-0ec21bbf7208`
Grouped report: `Docs/researches/groups/group-007544-0ec21bbf7208_research.md`

## `sources/perfetto/src/trace_redaction/verify_integrity.h`
- Purpose: declares the integrity-verification collector.
- Important symbols: override of `Collect`, plus helper methods `OnFtraceEvents`, `OnFtraceEvent`, `OnTraceStats`, and `OnBufferStats`.
- Integration role: formalizes the “validate before collect/build/transform” stage while still fitting into the collector interface.
- Study notes/risk: include order is slightly unusual because `trace_redaction_framework.h` precedes the include guard, but the file remains functionally standard.
