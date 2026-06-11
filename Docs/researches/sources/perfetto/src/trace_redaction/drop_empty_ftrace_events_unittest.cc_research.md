# Research: sources/perfetto/src/trace_redaction/drop_empty_ftrace_events_unittest.cc

Source group: `group-007543-ec5f98e9b7fa`
Grouped report: `Docs/researches/groups/group-007543-ec5f98e9b7fa_research.md`

## `sources/perfetto/src/trace_redaction/drop_empty_ftrace_events_unittest.cc`
- Purpose: tests retention of non-empty events, dropping of empty individual events, and resulting empty bundle contents.
- Important symbols: `DropsNothing`, `DropsEvent`, `DropsFtraceEvents`.
- Dependencies: generated trace/ftrace protos, gtest.
- Integration role: codifies the exact “empty” definition used after prior field-pruning transforms.
- Risks/study notes: final test expects `ftrace_events().event_size()==0`, confirming this transform alone does not remove the bundle.
