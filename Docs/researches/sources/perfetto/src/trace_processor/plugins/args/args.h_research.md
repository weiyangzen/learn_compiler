# Research: sources/perfetto/src/trace_processor/plugins/args/args.h

Source group: `group-007529-a193fe8a0faf`
Grouped report: `Docs/researches/groups/group-007529-a193fe8a0faf_research.md`

## `sources/perfetto/src/trace_processor/plugins/args/args.h`
Declares the two sqlite function wrappers and their reusable per-function `Context` state. Important configuration is `kName`, fixed arity, `ArgExtractor` for direct lookups, and a prebuilt filtered `ArgTable::ConstCursor` for JSON conversion. Integration role is binding trace storage and helper state into sqlite UDF registrations; risk is state reuse assumptions if underlying cursor/filter semantics change.
