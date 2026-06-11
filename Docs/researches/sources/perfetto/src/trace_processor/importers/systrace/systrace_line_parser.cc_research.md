# Research: sources/perfetto/src/trace_processor/importers/systrace/systrace_line_parser.cc

Source group: `group-007517-f3a9fee2ed60`
Grouped report: `Docs/researches/groups/group-007517-f3a9fee2ed60_research.md`

## `sources/perfetto/src/trace_processor/importers/systrace/systrace_line_parser.cc`
Purpose: converts a tokenized systrace line into semantic trace updates across many subsystems. It updates thread/process identity, parses key-value args, and dispatches on `event_name` to sched, binder, thermal, clock, workqueue, RSS, and systrace-print handlers.

Important symbols/configuration: constructor interns several common event/category keys. `ParseLine` handles `sched_switch` via `FtraceSchedEventTracker`, print/tracing mark lines via `SystraceParser`, `sched_waking`/blocked reason via `ThreadStateTracker`, counter-style events via `EventTracker` on specific track blueprints, binder events via `BinderTracker`, workqueue slices via `SliceTracker`, and `rss_stat` via `RssStatTracker`. Risks/study notes: argument parsing is naive split-on-space/split-on-`=` logic and can mis-handle values containing spaces or extra `=`; there is also an apparent bug in `rss_stat` where `curr` is only assigned when `opt_curr` is missing, which inverts the intended condition.
