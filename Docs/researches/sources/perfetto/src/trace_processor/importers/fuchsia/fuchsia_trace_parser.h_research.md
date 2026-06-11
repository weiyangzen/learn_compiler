# Research: sources/perfetto/src/trace_processor/importers/fuchsia/fuchsia_trace_parser.h

Source group: `group-007509-79aade11814a`
Grouped report: `Docs/researches/groups/group-007509-79aade11814a_research.md`

## `sources/perfetto/src/trace_processor/importers/fuchsia/fuchsia_trace_parser.h`
- Purpose: class declaration for the sorted Fuchsia parser and its per-thread scheduler state.
- Important symbols: nested `Thread` caches `last_ts`, open sched-slice row, and open thread-state row; `Arg` wraps parsed FXT argument name/value; `ParseArgs` is a reusable static utility shared with tokenization logic.
- Dependencies/integration: derives from `TraceSorter::Sink<FuchsiaRecord, FuchsiaTraceParser>`, which is the key integration point between tokenization and sorted parsing.
- Risks/study notes: `threads_` is keyed by raw `uint64_t tid`, not `UniqueTid`, so lifecycle resolution happens lazily through `ProcessTracker` during parse rather than at tokenization time.
