# Research: sources/perfetto/src/trace_redaction/redact_sched_events_unittest.cc

Source group: `group-007544-0ec21bbf7208`
Grouped report: `Docs/researches/groups/group-007544-0ec21bbf7208_research.md`

## `sources/perfetto/src/trace_redaction/redact_sched_events_unittest.cc`
- Purpose: comprehensive unit tests for switch, compact-sched switch, waking ftrace events, and compact-sched waking filtering/timestamp repair.
- Coverage highlights: confirms `ClearComms` only clears non-target comms; `ChangePidTo<>` verifies pid rewriting for non-target wakees/switch targets; compact-sched tests verify intern-table growth, retention of shared comms, and rewriting of packed pid arrays.
- Important behavioral tests: compact waking tests validate associative-array row filtering and the timestamp “bucket” repair when rows are removed, including thrashing keep/drop patterns.
- Study notes/risk: many tests encode low-level implementation details of packed representation and current merge/redaction rules; changing how compact sched is normalized would likely require broad test rewrites.
