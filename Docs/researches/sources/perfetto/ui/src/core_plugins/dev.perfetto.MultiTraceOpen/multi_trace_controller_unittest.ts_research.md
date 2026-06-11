# Research: sources/perfetto/ui/src/core_plugins/dev.perfetto.MultiTraceOpen/multi_trace_controller_unittest.ts

Source group: `group-007582-901420a6531f`
Grouped report: `Docs/researches/groups/group-007582-901420a6531f_research.md`

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.MultiTraceOpen/multi_trace_controller_unittest.ts`
- Purpose: verifies controller state transitions, error mapping, openability checks, and async analysis completion.
- Important symbols/config: `FakeTraceAnalyzer` simulates progress and injected errors; helper builders cover analyzed/analyzing/error trace states.
- Dependencies/integration/risks: strong unit coverage for controller logic only; it does not model array-index race conditions from mid-analysis deletion because tests use controlled timing.
