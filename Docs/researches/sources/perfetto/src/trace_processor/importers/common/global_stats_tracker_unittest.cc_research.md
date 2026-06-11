# Research: sources/perfetto/src/trace_processor/importers/common/global_stats_tracker_unittest.cc

Source group: `group-007503-a8c228863ceb`
Grouped report: `Docs/researches/groups/group-007503-a8c228863ceb_research.md`

## `sources/perfetto/src/trace_processor/importers/common/global_stats_tracker_unittest.cc`
Purpose: validates scoping, update semantics, indexed stats behavior, and misuse checks for `GlobalStatsTracker`.

Important symbols/configuration:
- Tests global-scope context ignoring, machine+trace scoping, increment behavior, indexed stats, row reuse on updates, and crash-on-contract-violation cases.
- Also asserts no current stat uses `kMachine` or `kTrace` scope alone.

Dependencies/integration:
- Works directly with `TraceStorage` plus `GlobalStatsTracker`.

Risks/study notes:
- Death tests document strict programmer-error handling for wrong scope/type usage.
- The final scope-audit test is a guard against future `stats.h` changes without corresponding coverage.
